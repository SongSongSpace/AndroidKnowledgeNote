# WebRTC 基本原理

排查实时通话失败时，先确认断点在采集、协商、网络、加密还是媒体处理。WebRTC 是一套实时通信 API 和协议，浏览器通过 WebRTC API 调用，Android 应用也可集成原生实现。视频通话、语音和任意应用数据可使用同一套建连机制。核对日期 2026-11-30。[W3C WebRTC](https://www.w3.org/TR/webrtc/) · [RFC 8825](https://www.rfc-editor.org/rfc/rfc8825.html)。

## 从采集到传输

1. **采集与轨道。** 摄像头、麦克风、屏幕分别提供媒体源，由采集 API 交给本地轨道。先检查权限和源是否有输出，再检查轨道是否被加入连接、方向是否符合预期。浏览器与 Android 对象入口见 [[概念与机制/RTC/WebRTC媒体采集对象]]、[[概念与机制/RTC/WebRTC Android Native API]]。
2. **信令与协商。** 应用自行选择信令承载并交换 Offer/Answer 与 ICE 候选。SDP 描述媒体段、方向、编解码器和传输参数。浏览器基线见音频 Opus/G.711 和视频 VP8/H.264 的规范要求，实际协商结果看双方 SDP；VP9 等能力随实现和构建变化。见 [[概念与机制/RTC/WebRTC SDP]]、[[概念与机制/RTC/RTC信令与建连流程]]。[RFC 7874](https://www.rfc-editor.org/rfc/rfc7874.html) · [RFC 7742](https://www.rfc-editor.org/rfc/rfc7742.html)。
3. **网络路径。** ICE 收集并检查候选对，需要时 STUN 获得反射地址，TURN 提供中继。媒体通常经 UDP 路径，TURN 客户端到服务器可以按部署走其他受支持的传输；信令走 TCP 也不能推断媒体走 TCP。见 [[概念与机制/网络/NAT]]、[[概念与机制/网络/NAT穿透]]。[RFC 8445](https://www.rfc-editor.org/rfc/rfc8445.html)。
4. **媒体与数据。** RTP 承载媒体，RTCP 提供控制和反馈，DTLS-SRTP 协商密钥以保护媒体。DataChannel 则用 SCTP over DTLS，可按通道配置有序性和部分可靠性，延迟仍取决于网络和拥塞。若经 SFU 或 MCU，需确认 DTLS-SRTP 的实际端点；到服务器的跳段加密本身不提供跨服务器的应用端到端加密。[RFC 8825](https://www.rfc-editor.org/rfc/rfc8825.html) · [RFC 8831](https://www.rfc-editor.org/rfc/rfc8831.html)。

## Android 权限与硬件

按采集路径判断权限。摄像头与录音用到时分别声明并请求 `CAMERA`、`RECORD_AUDIO`；网络通信声明 `INTERNET`，按普通权限处理。音频路由、设置和蓝牙按具体 API 核对，不能把 `MODIFY_AUDIO_SETTINGS` 当作每条媒体路径统一的运行时授权。抓屏经系统 MediaProjection 授权，见 [[操作与方案/媒体采集/Android抓屏方案]]。把摄像头或 OpenGL ES 特性设为必需会影响设备筛选，应根据应用的实际必需能力声明。原生 SDK 版本、硬件编解码和设备覆盖待项目验证。[运行时权限](https://developer.android.com/training/permissions/requesting) · [uses-feature](https://developer.android.com/guide/topics/manifest/uses-feature-element)。

## 继续定位与扩展

先对照连接状态和 ICE 路径，再查选中的编解码器、发送/接收轨道、码率和丢包，最后检查渲染或音频播放。音频处理可进一步查 AEC、NS 与抖动缓冲（如 libwebrtc NetEQ），视频再查拥塞控制与带宽适配。重连、跨平台信令、SFU/MCU 拓扑和业务数据通道属于各项目须另行验证的设计。

WebCodecs 提供较底层的编解码接口，WebTransport 面向客户端与服务器的流和数据报；它们各有部署和浏览器支持条件。Wasm 可用来承载自定义处理逻辑，性能收益需按实现和负载测量。[WebCodecs](https://www.w3.org/TR/webcodecs/) · [WebTransport](https://www.w3.org/TR/webtransport/)。
