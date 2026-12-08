# WebRTC 怎样采集和发送音视频？

打开摄像头后，本地预览能看到画面，对端仍可能什么都看不到。中间还需要把采集结果组织成轨道、交给连接协商，再让对端接收并播放。

## 采集结果是什么？

摄像头、麦克风和屏幕都可以作为采集源。Web API 用 `MediaStreamTrack` 表示单条音频或视频轨道，用 `MediaStream` 把相关轨道组织在一起。例如，一个本地预览可以同时包含摄像头视频和麦克风音频，同一条视频轨道也可以交给远端连接。采集设备和权限按实际功能确定；只接收媒体的一端可能没有本地采集需求。[[采集-Android抓屏方案技术总结|Android 屏幕采集]] [媒体采集与流规范](https://www.w3.org/TR/mediacapture-streams/)

## 轨道怎样交给对端？

把轨道交给 `RTCPeerConnection`，由它管理媒体发送、接收和协商。以浏览器为例，发送方可用 `addTrack()` 加入轨道；接收方在远端轨道事件到达后，把它绑定到播放端。协商方向决定谁发送、谁接收。连通性检查通过，只说明传输路径就绪，仍要确认轨道和播放端接起来了。[[WebRTC 两端怎样建立连接？|信令与建连]] [WebRTC 规范](https://www.w3.org/TR/webrtc/)

## Android 上，几个核心对象各管什么？

- **`PeerConnectionFactory`** 提供创建连接、媒体源和轨道的入口。持有它的组件负责管理相关资源的生命周期。
- **`PeerConnection`** 管理一次端到端连接，包括会话描述、ICE 候选和媒体收发。它对应 Web API 的 `RTCPeerConnection`。
- **`DataChannel`** 用来传文字、控制消息或二进制数据，由连接管理，适合传应用自己的消息，例如通话里的文字聊天。 [Android PeerConnectionFactory 源码](https://webrtc.googlesource.com/src/+/refs/heads/main/sdk/android/api/org/webrtc/PeerConnectionFactory.java) · [Android PeerConnection 源码](https://webrtc.googlesource.com/src/+/refs/heads/main/sdk/android/api/org/webrtc/PeerConnection.java) · [WebRTC 数据通道指南](https://webrtc.org/getting-started/data-channels)

退出通话时，按所有权关闭连接、停掉本次使用且无其他调用方的采集源，再解绑预览或播放端。重连时，可以逐项核对哪些对象沿用、哪些轨道需要重新接入。
