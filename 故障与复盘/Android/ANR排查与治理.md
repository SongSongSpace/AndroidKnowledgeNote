# ANR 排查与治理

收到一条 ANR 事件后，先确认系统判定的类型和对应时间窗，再定位主线程、工作线程或跨进程等待。原笔记只有通用思路，无现场 trace、用户路径或修复结果。核对日期 2026-11-30。

## 从类型判断时间窗

- **输入分发超时。** Android 官方指南给出的默认值是 5 秒。还要区分有焦点窗口但输入未响应、没有可接收输入的焦点窗口等情形。
- **广播超时。** 依据 `FLAG_RECEIVER_FOREGROUND` 和 Android 版本。官方给出的 Android 13 及以下默认值为前台优先级 10 秒、后台优先级 60 秒，Android 14 及以上分别可在 10–20 秒、60–120 秒之间随 CPU 饥饿程度变化。冷启动计入，异步广播到 `PendingResult.finish()` 才算完成。
- **执行 Service 超时。** 指启动和执行相应生命周期方法的时限，官方默认前台 20 秒、后台 200 秒。另行核对 `startForegroundService` 后未及时提升为前台服务的超时。
- 超时可能随设备实现变化。其他类型如 ContentProvider、JobService 也各自有条件，先读系统事件原文。[Android ANR 诊断指南](https://developer.android.com/topic/performance/anrs/diagnose-and-fix-anrs)。

## 从堆栈到可验证的根因

1. 记录版本、型号、系统、ANR 类型、时间和用户路径。线上从 Android vitals 查同簇事件。可复现时收集 bugreport 或系统 ANR trace，按时间对照 Perfetto。API 30 及以上可按条件查 `ApplicationExitInfo`，`getTraceInputStream()` 可能无记录。[Android ANR 概览](https://developer.android.com/topic/performance/issues/anr) · [ApplicationExitInfo](https://developer.android.com/reference/android/app/ApplicationExitInfo)。
2. 主线程若在等待锁，继续追持锁线程及其等待。Binder 卡住时找服务端及延迟。若主线程在运行，检查同步 I/O、大 JSON 解析、布局和频繁绘制。若线程长期可运行却未获调度，结合 CPU、系统负载、内存压力和 GC 事件判断。单个晚到的主线程空闲栈可能已经错过阻塞窗口。
3. 按证据修复和复验。迁出耗时 I/O 或计算，缩小共享临界区，排查 Binder 等待链，降低复杂布局或重绘的开销。复跑同一操作路径，比较延迟和对应 ANR 簇。没有复现和对照材料时把原因记录为待验证。

## 应用内卡顿监控

原草稿用工作线程向主 Looper 投递标记，等待约 5 秒后检查标记是否已处理，并记录线程栈。它只能反映应用内标记未按时获调度，无法覆盖系统 ANR 的全部条件。调试可用 `StrictMode` 查部分主线程 I/O，或用 Looper 消息日志辅助定位长消息，明确监控成本和启用范围。此处未实现或运行原监控方案。
