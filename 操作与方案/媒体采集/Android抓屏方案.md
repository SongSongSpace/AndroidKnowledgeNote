# Android 抓屏方案

先分清要取本应用的窗口，还是录制、共享其他应用或整个屏幕。只取已有 View 窗口、Surface 或 SurfaceView 时，看相应 `PixelCopy` 重载的 API 和首帧条件。跨应用共享或录屏使用系统授权的 MediaProjection；ADB 截图只用于获授权的开发调试，设备管理策略可以限制截屏。核对日期 2026-11-30。[PixelCopy](https://developer.android.com/reference/android/view/PixelCopy) · [MediaProjection](https://developer.android.com/media/grow/media-projection)。

## MediaProjection 应用路径

1. **取得本次同意。** 从用户明确触发的入口调用 `MediaProjectionManager.createScreenCaptureIntent()`，用 Activity Result 回调检查授权成功和返回数据。取消时停止流程。每次新会话重新请求同意。
2. **建立前台服务。** 当目标 SDK 至少为 29 且运行在支持该要求的平台上，用声明为 `mediaProjection` 的前台服务维持会话。目标 API 34 及以上还需声明 `FOREGROUND_SERVICE` 与 `FOREGROUND_SERVICE_MEDIA_PROJECTION`。取得同意后启动服务并完成 `startForeground()`，再在服务侧调用 `getMediaProjection()`。[MediaProjectionManager](https://developer.android.com/reference/android/media/projection/MediaProjectionManager) · [前台服务类型](https://developer.android.com/develop/background-work/services/fgs/service-types#media-projection)。
3. **注册回调、建立输出。** 先注册 `MediaProjection.Callback`，再创建本次会话的 VirtualDisplay。先用最大窗口度量和当前 density 建立初始输出。采一帧可交给 ImageReader，录屏或实时投送可把编码器的输入 Surface 交给 VirtualDisplay。投送时后续编码、传输和对端渲染需要分别验证，见 [[导航/RTC学习与排障]]。
4. **尺寸与回收。** 用户选择单个应用或旋转时，从 `onCapturedContentResize()` 获取实际捕获大小，调整 VirtualDisplay 和输出 Surface；受支持时可用可见性回调处理预览。在 `onStop()` 或用户主动停止路径统一清理编码器、VirtualDisplay、Surface 和服务，并更新界面。清理应能重复触发且只释放一次。

## 系统版本与目标 SDK

- **Android 5 至 9。** MediaProjection 自 API 21 可用。旧系统和系统组件的内部屏幕缓冲区权限属于不同场景。Android 10 收紧无用户同意的屏幕缓冲区访问，不能把内部权限或某种截图工具的表现推广为普通应用 API。[Android 10 隐私变更](https://developer.android.com/about/versions/10/privacy/changes)。
- **Android 12L。** 系统等比缩放并居中把捕获内容渲染到 Surface。输出容器与捕获区域宽高比不同时可能留边。
- **Android 14 与 14 QPR2。** 每会话同意和单次 VirtualDisplay 约束应作为发布实现基线，目标 API 34 及以上尤其要处理复用授权数据或重复创建导致的 `SecurityException`、未先注册回调导致的 `IllegalStateException`。Android 14 QPR2 的应用共享可让用户只选一个应用窗，不能始终假设捕获尺寸等于整屏。[MediaProjection API](https://developer.android.com/reference/android/media/projection/MediaProjection) · [应用屏幕共享](https://developer.android.com/about/versions/14/features/app-screen-sharing)。
- **Android 15 及以后。** 在目标 API 35 及以上时，不可由 `BOOT_COMPLETED` 启动 mediaProjection 前台服务。在支持状态栏共享提示的版本上核对点击停止和锁屏的回调与清理。用户也可主动停止，另一次投屏会话也可能终止当前会话。[前台服务类型](https://developer.android.com/develop/background-work/services/fgs/service-types#media-projection) · [投屏状态与停止](https://developer.android.com/media/grow/media-projection)。
- **Android 16 QPR2 的 DPU 回读。** AOSP 将它描述为 OEM 设备实现与系统截图路径的优化，使用系统 ScreenCapture 和硬件支持。原稿提到的系统属性、整屏限制和受保护层限制属于该实现文档范围。普通应用仍以公开 MediaProjection 为接口，是否获得任何硬件收益待设备测量。[AOSP DPU 回读](https://source.android.com/docs/core/graphics/productionized-dpu-readback)。

## 验收与黑屏定位

先检查授权、服务和回调，再看首帧时间、Surface 尺寸和编码器是否仍消费。黑帧可能源于受保护窗口、片源、没有可用首帧、停止后继续处理或正常黑色内容。像素采样只是一项诊断信号。安全窗口及受保护媒体应按平台行为处理。音频采集另核对麦克风或 Playback Capture、权限及源端捕获政策。[音视频捕获](https://developer.android.com/media/platform/av-capture)。

发布候选至少验证授权成功及取消、窗口/整屏、旋转、锁屏或用户停止、重新授权、受保护内容及退出后资源释放。需发布到 Play 时按目标 API 和 App content 提示确认前台服务声明，保存用途及演示证据。旧稿的 Java 片段只是实现草稿，本次未在应用或真机运行。[Google Play 前台服务要求](https://support.google.com/googleplay/android-developer/answer/13392821?hl=en)。
