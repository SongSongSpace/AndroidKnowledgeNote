# WebRTC SDP

拿到 offer 和 answer 后，怎样判断音视频有没有协商成功，以及什么时候该转查 ICE？SDP 描述会话，Offer/Answer 用它协商媒体计划。信令负责把描述送给对端，ICE 负责找可用路径。浏览器应用描述的调用顺序见 [[概念与机制/RTC/RTC信令与建连流程]]。核对日期 2026-11-30。[SDP RFC 8866](https://www.rfc-editor.org/rfc/rfc8866.html) · [Offer/Answer RFC 3264](https://www.rfc-editor.org/rfc/rfc3264.html) · [JSEP RFC 9429](https://www.rfc-editor.org/rfc/rfc9429.html)。

## 从会话级读到媒体级

SDP 每行使用单字符字段名和等号，按规定顺序组织。会话区从 `v=` 开始，到第一个 `m=` 之前。媒体区由每条 `m=` 开启。会话级属性是否适用于某个媒体段，要看该属性的定义和媒体级取值。

- `v=0` 是 SDP 版本。 `o=` 包含会话标识、版本和地址信息，可用于区分会话及修订。 `s=` 是会话名，JSEP 生成的描述常写 `s=-`。 `t=0 0` 表示无时间限期。
- `m=audio 9 UDP/TLS/RTP/SAVPF 96 0 8` 依次表示媒体类型、端口、传输配置和格式编号。WebRTC 该 RTP 配置使用 DTLS 建立密钥，媒体走 SRTP。候选尚未提供时，JSEP 示例会出现端口 9、`c=IN IP4 0.0.0.0`，真正的路径仍需检查所选候选对。数据通道通常另在 `m=application` 协商 SCTP。
- `a=mid:a1` 标识媒体段，供 BUNDLE 等机制引用。 `a=rtpmap:96 opus/48000/2` 把当前协商中的负载类型 96 映射到 Opus；0 和 8 可对应 PCMU 和 PCMA。 `a=fmtp` 给出格式参数，例如 RTX 的 `apt` 指向要重传的负载类型。 `a=extmap` 映射 RTP 头部扩展编号。 `a=msid` 关联轨道及流标识，`a=msid-semantic` 表示相应语义。
- `a=ice-ufrag` 和 `a=ice-pwd` 是连接检查凭证。 `a=candidate` 携带候选基础标识、组件、传输、优先级、地址、端口和类型等。常见类型有 host、srflx、prflx 和 relay。 `a=ice-options:trickle` 声明支持增量交换，`a=end-of-candidates` 表明对应范围的候选发送完成。[Trickle ICE RFC 8838](https://www.rfc-editor.org/rfc/rfc8838.html)。
- `a=fingerprint` 绑定 DTLS 证书指纹，握手时比对证书。指纹保护依赖信令中传来的指纹可信。Offer 的 `a=setup:actpass` 允许 Answer 选择 `active` 或 `passive`；`active` 端启动 DTLS 握手。[RFC 5763](https://www.rfc-editor.org/rfc/rfc5763.html)。

## 对照 Offer 与 Answer

示意 Offer 有 `mid=a1` 的音频段和 `mid=v1` 的视频段，音频提供 `96=Opus, 0=PCMU, 8=PCMA`，视频提供 VP8 与对应 RTX。Answer 依原顺序保留相应媒体段，只保留自己接受的兼容音频配置，并可用端口 0 拒绝视频段。读取两端方向时从各自视角理解。Offer 为 `sendonly` 时，接收方通常以 `recvonly` 接受，或用 `inactive` 表示停用。格式参数和扩展按各自协商规则处理。

`a=group:BUNDLE a1 v1` 在 Offer 中提议复用传输。结合 Answer 中接受的组和媒体段，再确认实际结果。相同的端口或 ICE 凭证只是观察线索，组定义和 BUNDLE 协商规则才决定复用关系。被拒绝的媒体段应从接受组排除。[BUNDLE RFC 9143](https://www.rfc-editor.org/rfc/rfc9143.html)。

以上摘录只用于对照字段，省略了完整 SDP 结构、证书、候选和运行时参数。实际排障先检查双方是否成功设置描述和方向，再检查 ICE 候选对及 DTLS 状态，最后用媒体统计确认轨道是否真的在收发。Trickle 模式下可边交换描述边发送候选，候选还要关联到对应媒体段和 ICE 代次。
