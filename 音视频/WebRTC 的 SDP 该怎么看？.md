# WebRTC 的 SDP 该怎么看？

拿到一段 WebRTC Offer 或 Answer 时，可以先找三件事：**有哪些媒体、每路媒体接受什么方向和格式、两端准备怎样建立传输**。SDP 描述这些会话参数，应用通过信令交换它。完整的调用顺序见 [[WebRTC 两端怎样建立连接？#先交换什么？|Offer/Answer 的交换顺序]]。 [SDP（RFC 8866）](https://www.rfc-editor.org/rfc/rfc8866.html) · [JSEP（RFC 9429）](https://www.rfc-editor.org/rfc/rfc9429.html)

## 先找到会话级和媒体级

从开头到第一条 `m=` 是会话级；每条 `m=` 及其随后属性描述一个媒体段。下面是原笔记中音频和视频 Offer 的节选，省略了建连所需的部分字段。

```sdp
v=0
o=- 4962303333179871722 1 IN IP4 0.0.0.0
s=-
t=0 0
a=group:BUNDLE a1 v1
a=ice-options:trickle

m=audio 10100 UDP/TLS/RTP/SAVPF 96 0 8 97 98
c=IN IP4 203.0.113.100
a=mid:a1
a=sendrecv
a=rtpmap:96 opus/48000/2
a=rtpmap:0 PCMU/8000
a=rtpmap:8 PCMA/8000
a=rtpmap:97 telephone-event/8000
a=rtpmap:98 telephone-event/48000
a=fmtp:97 0-15
a=fmtp:98 0-15
a=setup:actpass

m=video 10100 UDP/TLS/RTP/SAVPF 120 121
c=IN IP4 203.0.113.100
a=mid:v1
a=sendrecv
a=rtpmap:120 VP8/90000
a=rtpmap:121 rtx/90000
a=fmtp:121 apt=120
a=setup:actpass
```

- `v=`、`o=`、`s=`、`t=` 分别给出 SDP 版本、会话标识信息、会话名称和时间。WebRTC 的 `m=` 也可能是 `application`，例如数据通道。
- `a=mid` 标识媒体段。`a=group:BUNDLE a1 v1` 提议让这两个段共享传输。是否最终共享要看 Answer 接受的分组。
- `a=sendrecv` 表示提议双向收发，另外还有 `sendonly`、`recvonly`、`inactive`。`a=rtpmap` 把负载类型编号映射到具体格式，这里的 `96` 是 Opus。`a=fmtp` 给出附加参数，例如视频的 `apt=120` 说明该 RTX 负载负责重传编号 120 的媒体。`a=extmap` 用于映射 RTP 头扩展。 [SDP（RFC 8866）](https://www.rfc-editor.org/rfc/rfc8866.html) · [BUNDLE（RFC 8843）](https://www.rfc-editor.org/rfc/rfc8843.html)

## 对照 Answer，确认接受了什么

假设 Answer 的音频段如下。它只展示音频相关的几行，完整 Answer 还要按 Offer 的媒体段顺序描述各段，拒绝某段时将该段端口设为 0。

```sdp
m=audio 10100 UDP/TLS/RTP/SAVPF 96
a=mid:a1
a=sendrecv
a=rtpmap:96 opus/48000/2
a=setup:active
```

从中可以读到：本例接受 Opus 音频、两端都可发送和接收、Answer 一方主动发起 DTLS 握手。Offer 里的 `actpass` 表示由 Answer 确定角色。实际会话可能接受多种格式，排查某一刻使用了哪种编码时，再结合媒体统计或日志。 [JSEP（RFC 9429）](https://www.rfc-editor.org/rfc/rfc9429.html)

## 地址和加密参数在哪里？

- **地址**。`c=` 和 `m=` 有连接地址和端口字段；用 ICE 建连时，排查实际数据路径要看选中的候选对。`a=candidate` 描述地址、端口、传输协议、优先级和类型，常见类型有 `host`、`srflx` 和 `relay`。
- **候选交换**。`a=ice-ufrag` 和 `a=ice-pwd` 是 ICE 检查用的凭证。支持 Trickle ICE 时，部分候选可以在初始描述之后单独发送；`a=end-of-candidates` 标记这批候选结束。
- **加密**。`a=fingerprint` 用来核对 DTLS 对端证书指纹。`UDP/TLS/RTP/SAVPF` 对应通过 DTLS 协商密钥的安全 RTP 媒体传输，`a=setup` 则表明 DTLS 角色。 [JSEP（RFC 9429）](https://www.rfc-editor.org/rfc/rfc9429.html) · [Trickle ICE（RFC 8838）](https://www.rfc-editor.org/rfc/rfc8838.html)
