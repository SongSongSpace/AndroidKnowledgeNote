# WebRTC 两端怎样建立连接？

#信令

两个人打开通话页面，应用已经知道要把谁和谁连在一起。接下来，两端还需要商定发什么媒体、找到一条能传数据的路径，并建立加密传输。WebRTC 提供连接和媒体处理能力，应用负责把建连消息送到对端。 [WebRTC 建连指南](https://webrtc.org/getting-started/peer-connections)

## 先交换什么？

用 Web API 举例，发起方创建 `RTCPeerConnection`，按需求加入音视频轨道或数据通道，然后发起 Offer/Answer：

1. 发起方创建 Offer，用 `setLocalDescription()` 应用它，再通过应用的信令通道发给对端。
2. 接收方用 `setRemoteDescription()` 应用 Offer，创建 Answer，用 `setLocalDescription()` 应用 Answer，再发回去。
3. 发起方收到 Answer 后应用远端描述。双方因此知道这次会话接受哪些媒体、按什么方向收发，以及用哪些参数继续建立传输。

信令通道还要传递 ICE 候选，可以使用现有的消息通道，例如 WebSocket。想看媒体描述中的字段，见 [[WebRTC 的 SDP 该怎么看？]]。 [JSEP（RFC 9429）](https://www.rfc-editor.org/rfc/rfc9429.html)

## 候选地址交换完，就一定能直连吗？

ICE 会用双方提供的候选做连通性检查，从可用的候选对中选路径。候选可能来自本机网络接口、STUN 得到的映射地址或 TURN 中继。使用 Trickle ICE 时，可以边收集边发候选，检查也可以较早开始。远端候选由应用交给 `addIceCandidate()`；如果它早于对应的远端描述到达，可以先暂存，等描述应用成功后再交给连接。[[网络基础速览#两端怎么建立连接？|直连与中继]] [Trickle ICE（RFC 8838）](https://www.rfc-editor.org/rfc/rfc8838.html) · [WebRTC 规范](https://www.w3.org/TR/webrtc/)

路径建立后，DTLS 握手为媒体的 SRTP 传输建立密钥。音视频和数据通道可以共用底层连接，数据通道提供独立的消息传输接口。[[WebRTC 怎样采集和发送音视频？|媒体轨道和数据通道]] [WebRTC 安全架构（RFC 8827）](https://www.rfc-editor.org/rfc/rfc8827.html)

## 通话连不上，从哪里查？

- **Offer 或 Answer 没有应用成功**。检查信令是否到达、对应哪一次会话、设置描述时报了什么错。
- **描述已应用，ICE 仍失败**。检查候选是否及时交换，再看网络可达性和 TURN 中继是否可用。
- **连接就绪，但没有声音或画面**。检查采集源、轨道是否加入连接、对端有没有收到轨道，以及播放端是否已经绑定。只出现音频失真时，可沿信号链排查。[[WebRTC 采集端没声音，接收端为什么有刺耳声？]]
