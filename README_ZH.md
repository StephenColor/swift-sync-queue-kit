![SyncQueueKit](assets/01-banner.png)

# SyncQueueKit

**离线优先的写入：熬过隧道、崩溃和连点两次。**

每个要往 REST API 保存数据的 App，都埋着同样四个坑。用户在电梯里的修改随着请求失败一起消失；
连点两次保存，服务器多出一条记录；请求途中崩溃，App 和服务器对“到底发生了什么”各执一词；
两台设备改同一条笔记，后写的悄悄覆盖先写的。重试会让这四个坑都更深，因为只有服务器能分辨
“这是重试”还是“这是新的一次修改”，重试才是安全的。

`SyncQueueKit` 一次把这些做对：持久化操作日志、幂等重放、未发送变更合并、退避重试、断网暂停、
版本冲突挂起，外加两块把状态讲给人听的 UIKit 界面。

纯 Swift · UIKit · iOS 15+ · 零第三方依赖 · 不用 SwiftUI · Swift 6 严格并发零警告

**[English](README.md) · [中文](README_ZH.md)**

---

## 四个同步坑，以及它怎么解

| 朴素的同步实现 | SyncQueueKit |
|---|---|
| 请求失败，修改丢失 | 发送**之前**写进磁盘并 `fsync` |
| 崩溃后重试产生重复写入 | 用同一个幂等键重放，服务器去重 |
| 离线改五次，发五次请求 | 只要一次都没发出去，就合并成一次 |
| 失败后疯狂重试打爆服务器 | 指数退避 + 抖动，并遵循 `Retry-After` |
| 断网照常消耗重试次数 | `NWPathMonitor` 暂停排水，恢复后自动继续 |
| 409 之后一方的修改被丢掉 | 两份都挂起，由 App 或用户决定 |
| 更新超过它依赖的创建 | 按记录排序：最早未解决的变更优先 |

![操作日志](assets/02-queue.png)

## 包里有什么

**`SyncQueue`** —— 引擎。一个 actor 持有有序操作日志、单飞排水循环，并用一个
`SyncQueueSnapshot` 描述界面需要的全部状态。

**`FileOperationLog`** —— `snapshot.json` 加只追加的 `log.wal`。每条记录是
`[长度][CRC32][JSON]` 并带单调递增序列号；快照记录水位线，因此把已经并入快照的 WAL 再回放
一遍是空操作。崩溃留下的不完整尾部会在启动时被检测并截断，发生在下一次写入之前，所以后面的
记录永远不会藏在它后面。`MemoryOperationLog` 是同一协议的无盘版本，供测试与预览。

**先落盘，后发送** —— “进行中，第 N 次尝试”这条记录先追加并刷盘，然后才调用传输层。请求途中
崩溃，重启后以同一个键重放为待处理，服务器返回它原本的结果：至少一次投递，效果上只发生一次。

**幂等** —— `enqueue` 接受调用方给的键，或自动生成。仍在排队的键会去重；已完成的键被记住
（默认 512 个，持久化）并拒绝。重试按钮从此不再危险。

**合并** —— 离线时对同一条记录的两次编辑变成一次请求：`create + update` → `create`，
`update + update` → 深度 JSON 合并，`update + delete` → `delete`，`create + delete` →
什么都不剩。合并只在 `attempts == 0` 时发生，带调用方幂等键的草稿也永远不参与合并。

**退避与离线** —— `base * 2^(streak-1)`，带上限，加比例抖动；服务器给了 `Retry-After` 就听
服务器的。`NWPathMonitor` 在离线期间暂停排水、不消耗尝试次数，网络一恢复自动把攒下的排出去。

**按记录排序** —— 同一条记录里，最早未解决的操作是唯一有资格发送的；更新永远无法越过它依赖的
创建。

**冲突** —— 409 会把操作连同两份正文一起挂起。`keepLocal` 以服务器版本为基准重发，
`takeServer` 丢弃本地修改并调用回滚回调，`manual` 留给 `SyncConflictViewController` 交给
用户。

![冲突页面](assets/03-conflict.png)

**`SyncStatusBannerView`** —— 同步中 / 等待 / 离线 / 冲突 / 失败，由快照驱动。支持动态字体、
深色模式、从右到左镜像与无障碍标签。

![五种横幅状态](assets/06-banner-states.png)

**`SyncConflictViewController`** —— 两份副本、两个版本、三个决定。支持动态字体；在无障碍字号下
按钮改为纵向排列。

![引擎内部](assets/05-api.png)

**演示、测试、基准** —— 可直接运行的 UIKit 演示工程，13 个测试文件、210 个 XCTest 用例，
以及 CI 的真实 iOS 模拟器上跑出的 `XCTMetric` 基准——从不估算。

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

// 这个调用返回时，变更已经在磁盘上。
try await queue.enqueue(
    SyncOperationDraft(
        entity: SyncEntityKey(type: "note", id: note.id),
        method: .update,
        payload: try JSONEncoder().encode(note),
        baseVersion: note.serverVersion
    )
)
```

## 在 Codemagic M2 / Xcode 27.2 上实测

Codemagic `mac_mini_m2`（Apple M2）、Xcode 27.2、iOS 模拟器，build
`6b2b34b86bfedbae477ad14e`，229.1 s，开启 `SWIFT_STRICT_CONCURRENCY=complete` 与
`SWIFT_TREAT_WARNINGS_AS_ERRORS=YES`：

**Executed 210 tests, 0 failures · 0 Swift warnings · 0 errors**（含横幅与冲突页的 UIKit 测试）。

| 基准 | 内容 | 平均耗时（RSD） | 峰值内存 |
|---|---|---|---|
| 入队 ×1,000 | 内存日志 | 625.0 ms（15.0%） | 28.4 MB |
| 入队 ×1,000 | 经过 WAL（不开 fsync） | 11.98 s（83.3%）† | — |
| 合并 ×1,000 | 同一条记录合并成一个操作 | 33.0 ms（13.4%） | — |
| 取消 ×1,000 | 排队中的变更 | 2.19 s（9.3%） | — |
| 回放 5,000 | 快照 + WAL | 61.0 ms（7.3%） | 34.1 MB |

† 共享 CI 机器上 5 次迭代在 0.95 s–23.93 s 之间（中位数 7.84 s），这一行主要受模拟器所在的
文件系统影响。所有数字均由 `tool/extract_metrics.py` 从本次运行的 `xcodebuild.log` 解析，
从不估算。

![实测，而非估计](assets/04-benchmarks.png)

真实模拟器运行还抓出并修复了 3 个引擎缺陷：空字符串幂等键在判断能否合并时没有被当成“无键”；
`CancellationError` 之后 `nextAttemptAt = now` 会让同一轮 drain 空转；`automaticRetry` 的
定时唤醒被 `automaticDrain` 开关误拦。

## 诚实边界

- **回滚是尽力而为**：队列与 App 模型是两个存储；丢弃变更后从服务器刷新即可一致。
- **取消在途请求，服务器结果未知**：那条操作的幂等键就是对账工具。
- **非 JSON 载荷退化为替换**：需要自定义合并，就把合并好的正文写进草稿。

## 包内的可运行 Demo

本仓库是公开展示页：文档、截图与 API 导览，**不含任何源码**（0 个 `.swift` 文件）。完整源码、
210 个测试与可运行的 UIKit 演示都在商业包里：

**`Examples/SyncQueueDemo`** —— 一个完整的 UIKit App，自带 Xcode 工程
（`SyncQueueDemo.xcodeproj`），8 个 Swift 源文件：可编辑、可排水的实时队列；专门制造 409 的
冲突实验室；带动态字体和从右到左开关的横幅画廊；以及在这台设备上跑的基准测试。没有 storyboard，
不联网，不需要 API Key。用 Xcode 打开，选任意 iPhone 模拟器按 Run 即可。

## 获取

完整源码、测试套件与演示 App 在 Gumroad 上，一次买断，商业授权：

**[SyncQueueKit for iOS — Offline-First Write Queue](https://stephencolor.gumroad.com/l/swift-sync-queue-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sync-queue-kit)** —— **$2.90**

同时准备上架 **Codester**，定价 **$15**；上线后在此补上真实链接。商业授权，30 天退款保证。

## 同系列套件

十款 UIKit 套件同一套规则：纯 Swift、不用 SwiftUI、零第三方依赖，每个数字都由真实 Apple 工具链
上的 `XCTMetric` 实测；Gumroad 各 `$2.90`，前三款另有 Codester `$15`：

| 套件 | 是什么 | 购买 |
|---|---|---|
| **AsyncFeedKit** | 后台 CoreText 排版、ImageIO 降采样与单飞解码池，让信息流不卡顿。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-async-feed-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sync-queue-kit) · [Codester](https://www.codester.com/items/78752/) |
| **TokenFlightKit** | 一个 actor 掌管 token、刷新航班与钥匙串，一百个并发 `401` 只换一次 token。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-token-flight-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sync-queue-kit) · [Codester](https://www.codester.com/items/78753/) |
| **StreamTextKit** | 面向逐 token AI 文本的 TextKit 2 增量排版：一个块重解析、一次写进文本存储。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-stream-text-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sync-queue-kit) · [Codester](https://www.codester.com/items/79097/) |
| **SyncQueueKit**（本套件） | 离线优先的 iOS REST 写入队列：WAL 持久化、幂等重放、合并、退避与 409 冲突处理。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-sync-queue-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sync-queue-kit) |
| **VoiceSessionKit** | iOS 实时语音会话引擎：会话状态机、打断策略、零分配 PCM 环形缓冲、vDSP 频谱、能量 VAD 与 UIKit 控件。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-voice-session-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sync-queue-kit) |
| **ResumableUploadKit** | 经得起断网与 App 被杀的大文件断点续传：actor 协调器拒绝陈旧结果、流式分片 SHA-256/MD5/CRC-32、自适应分片、双槽位防崩溃清单与 UIKit 进度中心。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-resumable-upload-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sync-queue-kit) |
| **SheetPhysicsKit** | 物理驱动的底部弹窗：闭式解弹簧、带精确反解的橡皮筋、UIScrollView 同款投影与 `snapBias`、带 generation 令牌的状态机、嵌套滚动仲裁器、键盘 + intrinsic 档位、Reduce Motion / VoiceOver 与纯 UIKit 转场层。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-sheet-physics-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sync-queue-kit) |
| **AgendaGridKit** | 扛得住夏令时、重叠与真实拖拽的日历时间轴：显式 Calendar 时间轴（23 h / 25 h 日）、带列宽扩展的重叠簇、带 `+N more` 的全天横幅、O(log N + K) 区间索引、吸附策略、generation 令牌异步提交 + 撤销/重做、可回收的可访问 UIKit 层。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-agenda-grid-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sync-queue-kit) |
| **TileCropKit** | 大图分片：EXIF 感知金字塔 + 缩放滞回、旋转视口 SAT 分片选择、带字节上限 LRU 与 generation 令牌的 actor 解码池、闭式内接裁剪几何、拖动合并撤销、分条带 PNG/JPEG/HEIC 导出与纯 UIKit 裁剪层。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-tile-crop-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sync-queue-kit) |
| **BiometricLockKit** | 像系统那样锁住 App：Face ID / Touch ID 与录入变更检测、加盐 150,000 轮 PBKDF2 PIN 与常数时间比对、无视改时钟的退避限制器、generation 令牌锁状态、切后台隐私遮罩与可访问的纯 UIKit 锁屏（200 项测试、0 警告）。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-biometric-lock-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sync-queue-kit) |

> **想要全部 10 款？** 直接入手 **[Swift/UIKit 10-in-1 全家桶 — US$19.90](https://stephencolor.gumroad.com/l/swift-uikit-10-in-1-bundle?utm_source=github&utm_medium=repo&utm_campaign=swift-sync-queue-kit-bundle)**（单买合计 $29.00，立省 $9.10 / 31% · 2,133 项测试、0 失败、0 警告 · 30 天退款）。

## 授权

商业授权，一次买断，详见 [`LICENSE-COMMERCIAL.md`](LICENSE-COMMERCIAL.md)。非开源，禁止再分发
源码。
