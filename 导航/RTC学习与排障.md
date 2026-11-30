# RTC 学习与排障

## 建连与采集路径

1. [[概念与机制/RTC/WebRTC基本原理|RTC-基本原理]]：先按采集、协商、网络、加密和媒体判断故障断点。
2. [[概念与机制/网络/NAT|网络-NAT]] → [[概念与机制/网络/NAT穿透|网络-NAT穿透 Hole Puching 技术]] → [[概念与机制/连接/P2P连接|架构-P2P 连接]]：理解双方为什么需要发现地址和穿透。
3. [[操作与方案/连接/WebSocket信令与UDP打洞|网络-P2P直连架构（WebSocket信令与UDP打洞）]] → [[概念与机制/RTC/RTC信令与建连流程|RTC-信令与建立连接流程]] → [[概念与机制/RTC/WebRTC SDP|RTC-WebRTC SDP详解]]：区分信令、候选地址与媒体协商，再按 SDP 的 Offer/Answer 核对方向、编解码和 BUNDLE。
4. [[概念与机制/RTC/WebRTC媒体采集对象|RTC-WebRTC 媒体采集API]]、[[概念与机制/RTC/WebRTC Android Native API|RTC-Android Native API]]：进入采集对象和 Android API；抓屏另见 [[操作与方案/媒体采集/Android抓屏方案|采集-Android抓屏方案技术总结]]。

## 待验证的排障方案

- 采集端无声、接收端有刺耳音频：[[操作与方案/RTC/采集端无声与接收端刺耳音频排查]]。原笔记没有现场录音或日志；该文提供分段定位顺序，并把底噪与增益等原因标为待验证假设。

原 RTC MOC 中的示例双链并非有效导航；以本页的实际文件链为准。
