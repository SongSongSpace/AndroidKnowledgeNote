# Lighthouse 局域网设备搜索库

想知道 Android SSDP 客户端如何把重复、更新和过期的报文转换成设备列表，可以从 Lighthouse 的发现入口读到内部状态。核对日期 2026-11-30，源码基线 `5f4cd05d22f867ed0cf2eda6f259661d4e3ea54b`。[项目仓库](https://github.com/ivanempire/lighthouse)。

## 从发现入口读到设备状态

1. 应用构建 `LighthouseClient`，调用挂起的 `discoverDevices(searchRequest)`，收集返回的 `Flow<List<AbridgedMediaDevice>>`。默认请求面向 `ssdp:all`，项目也提供单播与组播搜索模型。[客户端接口](https://github.com/ivanempire/lighthouse/blob/5f4cd05d22f867ed0cf2eda6f259661d4e3ea54b/lighthouse/src/main/java/com/ivanempire/lighthouse/LighthouseClient.kt)。
2. `RealSocketListener` 获取 Wi‑Fi 组播锁，创建 socket，加入组后发送搜索报文并接收 UDP 包。异常与取消场景需要检查 socket、组成员及锁是否释放，尤其应验证无报文到达时阻塞接收的退出行为。[Socket 实现](https://github.com/ivanempire/lighthouse/blob/5f4cd05d22f867ed0cf2eda6f259661d4e3ea54b/lighthouse/src/main/java/com/ivanempire/lighthouse/socket/RealSocketListener.kt)。
3. `LighthouseState` 在内部用 `MutableStateFlow` 保存列表。解析搜索响应、alive、update 和 byebye 时按设备 UUID 更新根设备或组件，并按最近时间戳和缓存有效期移除过期设备。对外客户端合并发现与过期流，使用 `distinctUntilChanged`。这里是按相等性去重，旧稿提到的时间防抖和按设备并发解析未在这条源码路径中发现。[设备状态](https://github.com/ivanempire/lighthouse/blob/5f4cd05d22f867ed0cf2eda6f259661d4e3ea54b/lighthouse/src/main/java/com/ivanempire/lighthouse/core/LighthouseState.kt) · [发现客户端](https://github.com/ivanempire/lighthouse/blob/5f4cd05d22f867ed0cf2eda6f259661d4e3ea54b/lighthouse/src/main/java/com/ivanempire/lighthouse/core/RealLighthouseClient.kt)。

## 适用范围与待验证

这个案例适合学习搜索请求建模、UDP 公告解析、状态更新及过期清理。设备摘要包含设备描述 URL，实际播放和遥控仍需要按服务协议继续实现。旧 Kotlin 伪代码只是应用层设想，实际接口以固定提交为准。待验证用例包括重复搜索的会话边界、断网和退出页面时的资源释放、重复公告去重，以及收不到 byebye 时的过期延迟。本次核对了公开源码，未做 Android 构建或设备实测。

协议细节见 [[概念与机制/网络/SSDP与UPnP]]，选择投屏链路见 [[操作与方案/投屏/设备发现与厂商生态]]。
