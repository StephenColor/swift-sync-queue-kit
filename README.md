![SyncQueueKit](assets/01-banner.png)

# SyncQueueKit

**Offline-first writes that survive the tunnel, the crash and the double tap.**

Every app that saves to a REST API has the same four bugs waiting for it. An edit made in a
lift disappears because the request failed and nobody kept it. A double tap creates two
records. A crash mid-request leaves the app and the server disagreeing about what happened.
Two devices edit the same note and the later write silently wins. Retrying makes all four
worse, because a retry is only safe when the server can tell it apart from a new change.

`SyncQueueKit` gets those right, once: a durable operation log, idempotent replay,
coalescing of unsent edits, backoff, offline pausing and conflict parking — plus the two
UIKit screens that explain the state to the person holding the phone.

Pure Swift · UIKit · iOS 15+ · no dependencies · no SwiftUI · Swift 6 strict-concurrency clean

**[English](README.md) · [中文](README_ZH.md)**

---

## The four bugs, and what the kit does about them

| Naive sync | SyncQueueKit |
|---|---|
| An edit is lost when the request fails | Written to disk and `fsync`ed **before** it is sent |
| A retry after a crash duplicates the write | The same idempotency key is replayed; the server dedupes |
| Five offline edits become five requests | Merged into one while none of them has been sent |
| A failed send hammers the server | Exponential backoff with jitter, `Retry-After` honoured |
| Being offline burns the retry budget | `NWPathMonitor` pauses draining, resumes on reconnect |
| A 409 loses one side of the edit | Both copies parked; the app or the user decides |
| An update overtakes the create it depends on | Per-record ordering: the oldest unresolved change goes first |

![The operation log](assets/02-queue.png)

## What the package ships

**`SyncQueue`** — the engine. One actor owning an ordered operation log, a single-flight
drain loop, and one `SyncQueueSnapshot` that describes everything the UI needs in one value.

**`FileOperationLog`** — `snapshot.json` plus an append-only `log.wal`. Each record is
`[length][CRC32][JSON]` with a monotonic sequence number; the snapshot carries a watermark,
so replaying an already-folded WAL is a no-op. A torn tail from a crash is detected and
truncated on launch, before the next write, so later records can never hide behind it.
`MemoryOperationLog` is the same protocol without the disk, for tests and previews.

**Durability before delivery** — the "in flight, attempt N" record is appended and flushed
before the transport is called. A crash during the request replays as pending under the same
key, and the server returns its original result: at-least-once delivery with an
exactly-once effect.

**Idempotency** — `enqueue` accepts a caller key or generates one. A queued key deduplicates;
a completed key is remembered (512 by default, persisted) and refused. The retry button stops
being dangerous.

**Coalescing** — offline edits to the same record become one request: `create + update` →
`create`, `update + update` → deep JSON merge, `update + delete` → `delete`, `create + delete`
→ nothing at all. Only while `attempts == 0`, and never for a draft carrying its own
idempotency key.

**Backoff and offline** — `base * 2^(streak-1)`, capped, with proportional jitter;
`Retry-After` wins over the computed curve. `NWPathMonitor` pauses draining offline without
spending attempts, and drains automatically on reconnect.

**Per-record ordering** — the oldest unresolved change of a record is the only one eligible
for it, so an update never overtakes the create it depends on.

**Conflicts** — a 409 parks the operation with both bodies. `keepLocal` rebases onto the
server version and retries, `takeServer` drops the change and calls your rollback handler,
`manual` hands it to `SyncConflictViewController`.

![The conflict screen](assets/03-conflict.png)

**`SyncStatusBannerView`** — syncing / waiting / offline / conflict / failed, driven by a
snapshot. Dynamic Type, dark mode, RTL mirroring and accessibility labels.

![Every state, one banner](assets/06-banner-states.png)

**`SyncConflictViewController`** — both copies, both versions, three decisions. Dynamic Type,
and buttons stack vertically at accessibility sizes.

![Inside the engine](assets/05-api.png)

**Demo, tests, benchmarks** — a runnable UIKit demo project, 13 test files with 210 XCTest
cases, and `XCTMetric` benchmarks measured on an iOS Simulator in CI, never estimated.

```swift
import SyncQueueKit

let log = try FileOperationLog(directory: appSupport.appendingPathComponent("sync"))
let queue = SyncQueue(
    storage: log,
    transport: MyAPITransport(client: client),
    network: NetworkPathObserver(),
    conflictResolver: ManualConflictResolver(),
    rollback: { _, _ in try? await store.refresh() }
)
await queue.start()

let banner = SyncStatusBannerView()
banner.bind(to: queue)

// Returns once the change is on disk.
try await queue.enqueue(
    SyncOperationDraft(
        entity: SyncEntityKey(type: "note", id: note.id),
        method: .update,
        payload: try JSONEncoder().encode(note),
        baseVersion: note.serverVersion
    )
)
```

## Verified on Codemagic M2 / Xcode 27.2

Codemagic `mac_mini_m2` (Apple M2), Xcode 27.2, iOS Simulator, build
`6b2b34b86bfedbae477ad14e`, 229.1 s, with `SWIFT_STRICT_CONCURRENCY=complete` and
`SWIFT_TREAT_WARNINGS_AS_ERRORS=YES`:

**Executed 210 tests, 0 failures · 0 Swift warnings · 0 errors** (including the UIKit tests
for the banner and the conflict screen).

| Benchmark | What it does | Mean (RSD) | Peak memory |
|---|---|---|---|
| Enqueue ×1,000 | into the memory log | 625.0 ms (15.0%) | 28.4 MB |
| Enqueue ×1,000 | through the WAL (no fsync) | 11.98 s (83.3%) † | — |
| Coalesce ×1,000 | one record into one operation | 33.0 ms (13.4%) | — |
| Cancel ×1,000 | queued changes | 2.19 s (9.3%) | — |
| Replay 5,000 | snapshot + WAL | 61.0 ms (7.3%) | 34.1 MB |

† Five iterations on the shared CI runner ranged from 0.95 s to 23.93 s (median 7.84 s); the
simulator's file system dominated that row. Every number is parsed from the CI log by
`tool/extract_metrics.py`, never estimated.

![Measured, not estimated](assets/04-benchmarks.png)

The simulator run also caught and fixed three engine defects before release: an empty-string
idempotency key was not treated as "no key" for coalescing; a `CancellationError` left
`nextAttemptAt = now` and made the same drain pass spin; and the `automaticRetry` wake-up was
blocked by the `automaticDrain` switch.

## Honest boundaries

- **Rollback is best effort** across the queue and your model; refreshing from the server
  after a dropped change makes them consistent.
- **A cancelled in-flight request has an unknown server outcome**; the operation's
  idempotency key is the tool for reconciling it.
- **Non-JSON payloads merge by replacement**; supply your own merge by writing the merged
  body into the draft.

## Runnable demo in the package

This repository is the public showcase: documentation, screenshots and the API tour — it
contains **no source code** (0 `.swift` files). The full source, the 210 tests and the
runnable UIKit demo ship in the commercial package:

**`Examples/SyncQueueDemo`** — a complete UIKit app with its own Xcode project
(`SyncQueueDemo.xcodeproj`), 8 Swift sources: a live queue you can edit and drain, a conflict
lab that forces 409s, a banner gallery with Dynamic Type and right-to-left switches, and
on-device benchmarks. No storyboard, no network, no API key. Open it in Xcode and press Run
on any iOS simulator.

## Getting it

The full source, the test suite and the demo app are on Gumroad — one-time purchase,
commercial licence:

**[SyncQueueKit for iOS — Offline-First Write Queue](https://stephencolor.gumroad.com/l/swift-sync-queue-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sync-queue-kit)** — **$2.90**

A **Codester** listing at **$15** is being prepared; the link will be added here once it is
live. Commercial licence, 30-day money-back guarantee.

## The series

Ten UIKit kits, same rules — pure Swift, no SwiftUI, no third-party dependencies, every
number measured by `XCTMetric` on real Apple tooling, `$2.90` each on Gumroad, the first
three also on Codester at `$15`:

| Kit | What it is | Buy |
|---|---|---|
| **AsyncFeedKit** | Background CoreText layout, ImageIO downsampling and a single-flight decode pool for feeds that must not hitch. | [Gumroad](https://stephencolor.gumroad.com/l/swift-async-feed-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sync-queue-kit) · [Codester](https://www.codester.com/items/78752/) |
| **TokenFlightKit** | One actor owns the token, the refresh flight and the keychain, so a hundred colliding `401`s cost one refresh. | [Gumroad](https://stephencolor.gumroad.com/l/swift-token-flight-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sync-queue-kit) · [Codester](https://www.codester.com/items/78753/) |
| **StreamTextKit** | Incremental TextKit 2 layout for token-by-token AI text: one block re-parsed, one write into the text storage. | [Gumroad](https://stephencolor.gumroad.com/l/swift-stream-text-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sync-queue-kit) · [Codester](https://www.codester.com/items/79097/) |
| **SyncQueueKit** *(this kit)* | Offline-first write queue for iOS REST apps: WAL durability, idempotent replay, coalescing, backoff and 409 conflicts. | [Gumroad](https://stephencolor.gumroad.com/l/swift-sync-queue-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sync-queue-kit) |
| **VoiceSessionKit** | Real-time voice session engine for iOS: session state machine, barge-in policies, zero-allocation PCM ring buffer, vDSP spectrum, energy VAD and UIKit controls. | [Gumroad](https://stephencolor.gumroad.com/l/swift-voice-session-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sync-queue-kit) |
| **ResumableUploadKit** | Resumable uploads that survive the network and the app being killed: actor coordinator with stale-result rejection, streaming chunk SHA-256/MD5/CRC-32, adaptive part sizing, dual-slot crash-safe manifests and a UIKit progress center. | [Gumroad](https://stephencolor.gumroad.com/l/swift-resumable-upload-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sync-queue-kit) |
| **SheetPhysicsKit** | Physics-driven bottom sheets: closed-form spring, rubber band with exact inverse, UIScrollView-style projection and `snapBias`, generation-tokened state machine, nested-scroll arbiter, keyboard + intrinsic detents, Reduce Motion / VoiceOver and a pure-UIKit presentation layer. | [Gumroad](https://stephencolor.gumroad.com/l/swift-sheet-physics-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sync-queue-kit) |
| **AgendaGridKit** | Calendar timelines that survive DST, overlaps and real drags: explicit-Calendar time axis (23 h / 25 h days), overlap clusters with column-span expansion, all-day banners with `+N more`, O(log N + K) interval index, snapping policy, generation-tokened async commits with undo/redo, recycled accessible UIKit layer. | [Gumroad](https://stephencolor.gumroad.com/l/swift-agenda-grid-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sync-queue-kit) |
| **TileCropKit** | Big images, tiled: EXIF-aware pyramid with zoom hysteresis, rotated viewport SAT tile selection, actor decode pool with byte-bounded LRU and generation tokens, closed-form inscribed crop geometry, coalescing undo, strip-sampled PNG/JPEG/HEIC export and a pure-UIKit crop layer. | [Gumroad](https://stephencolor.gumroad.com/l/swift-tile-crop-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sync-queue-kit) |
| **BiometricLockKit** | Lock it like the system does: Face ID / Touch ID with enrolment-change detection, salted 150,000-round PBKDF2 PIN with constant-time compare, backoff that ignores clock changes, generation-tokened lock state, app-switcher privacy curtain and an accessible pure-UIKit lock screen (200 tests, 0 warnings). | [Gumroad](https://stephencolor.gumroad.com/l/swift-biometric-lock-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sync-queue-kit) |

> **Want all 10 kits?** Get the **[Swift/UIKit 10-in-1 Bundle — US$19.90](https://stephencolor.gumroad.com/l/swift-uikit-10-in-1-bundle?utm_source=github&utm_medium=repo&utm_campaign=swift-sync-queue-kit-bundle)** (vs $29.00 individually · save $9.10 / 31% · 2,133 tests, 0 failures, 0 warnings · 30-day refund).

## Licence

Commercial licence, one-time purchase. See [`LICENSE-COMMERCIAL.md`](LICENSE-COMMERCIAL.md).
Not open source; redistribution of the source is not permitted.
