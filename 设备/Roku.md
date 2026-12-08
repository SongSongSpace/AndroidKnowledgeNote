# Roku

## 发现

手机在同一局域网内通过 SSDP 搜索 `roku:ecp` 服务，根据返回的地址识别提供 ECP 的 Roku 设备。 [Roku ECP 文档](https://developer.roku.com/dev/docs/external-control-api)

## 投屏

从支持投屏的手机应用点 Cast，选择 Roku，电视端需要有对应应用。项目里也可以安装自研 Receiver，按双方约定发送媒体地址、播放指令并接收回执。[[怎样通过自研接收端实现投屏和镜像？#媒体投屏时，手机需要发什么？|Roku 自研接收端案例]] [Roku 应用投屏说明](https://support.roku.com/article/360002990094)

## 镜像

兼容的 Android 或 Windows 设备可使用 Roku 的屏幕镜像功能，按电视提示允许连接。支持 AirPlay 的 Roku 型号也可用 iPhone 或 iPad 的「屏幕镜像」。 [Roku 媒体共享方式](https://support.roku.com/en-us/article/ways-to-share-media-from-your-phone)
