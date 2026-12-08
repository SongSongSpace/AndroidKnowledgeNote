# Amazon Fire TV

先查具体型号和系统。Fire TV Stick 4K Select（`AFTCA002`）运行 Vega OS，接收端应用的可用性和镜像能力按机型确认。自研 Receiver 原生部署到 Vega OS 时，要提交 Vega 应用包（VPKG）；Fire OS 的 APK 或 AAB 是另一条发布路径。 [Amazon 机型规格](https://developer.amazon.com/docs/device-specs/device-specifications-fire-tv-streaming-media-player?v=ftvstick4kselect) · [Amazon 应用提交流程](https://developer.amazon.com/docs/app-submission/publish-app-login-and-add-app)

## 发现

- 支持 DIAL 的设备可在同一局域网内通过 SSDP 搜索 `urn:dial-multiscreen-org:service:dial:1`，再用 DIAL 启动目标应用。DIAL 负责发现和启动，媒体数据走所选的投送通道。 [Amazon DIAL 文档](https://developer.amazon.com/docs/fire-tv/dial-integration)
- 走 Matter Casting 时，用手机端 Matter Casting SDK 搜索兼容的投屏目标。旧项目里的 Fling 发现方式见 [[发现设备速览#Amazon Fling|Amazon Fling 历史路径]]。 [Amazon Matter Casting 集成说明](https://developer.amazon.com/docs/fire-tv/matter-casting-integration)

## 投屏

手机应用和电视端内容应用都接入 Matter Casting 时，可用它发起并控制媒体播放。Amazon 有专门的 Vega OS 集成说明：手机端沿用 Matter Casting SDK，电视端有自己的内容应用接入步骤。 [Vega OS Matter Casting 集成](https://developer.amazon.com/docs/vega/2.0/vega-matter-casting-integration)

需要自定义播放指令和回执时，也可以分发自研 Receiver，由手机发送电视可访问的媒体地址。[[怎样通过自研接收端实现投屏和镜像？|自研接收端方案]]

## 镜像

在目标设备上检查「显示与声音」是否提供「启用显示镜像」，有该入口时再用兼容手机发起镜像。自研 Receiver 也可以接收手机持续发送的编码音视频，库里的 Fire TV 项目记录了这条实现路径。[[怎样通过自研接收端实现投屏和镜像？#屏幕镜像为什么要另外建立数据通道？|Fire TV 自研镜像流程]] [Amazon 镜像排查说明](https://digprjsurvey.amazon.com/csad/help/node/GA7K5AML6222YDEW)

## Vega OS 机型待核对

- Fire TV Stick 4K Select 是否开放 DIAL 和面向手机应用的遥控接口？按具体机型查证，控制接口也需要确认授权方式。
- 这台机型是否提供 DLNA 媒体播放或 Miracast 镜像？原调研的镜像记录未附测试过程，待实机确认。WebRTC 也只是曾考虑的接收端方案。
- 目标电视端应用还没安装时，Matter Casting 能否引导安装？开发文档里的启动已有内容应用与安装流程需要分别核对。
