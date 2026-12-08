# LG

## 发现

支持相关服务的 webOS 或 NetCast 电视，可以用 Connect SDK 在局域网内通过 SSDP 查找。要用 AirPlay 时，在兼容 LG 电视上开启 AirPlay，再从 Apple 设备的 AirPlay 列表里选电视。 [Connect SDK 发现说明](https://connectsdk.com/en/latest/guide-and/and-discovery-manager.html) · [LG AirPlay 支持机型](https://www.lg.com/us/support/help-library/how-to-use-airplay-what-lg-tvs-support-airplay-2-CT10000018-20151097893431)

## 投屏

Connect SDK 的 `WebOSTVService` 记录了通过 WebSocket 启动应用、播放媒体和控制播放的接口。部分遥控能力需要配对，具体可用项按机型和服务能力确认。 [Connect SDK WebOSTVService 文档](https://connectsdk.com/en/latest/apis-and/and-webostvservice.html)

支持 AirPlay 2 的型号，可从 iPhone、iPad 或 Mac 发送视频和照片。先查 LG 的机型支持列表，并确认设备在同一网络。 [LG AirPlay 支持机型](https://www.lg.com/us/support/help-library/how-to-use-airplay-what-lg-tvs-support-airplay-2-CT10000018-20151097893431)

## 镜像

兼容的 Android 手机可以从系统的屏幕共享入口选择支持 Screen Share 的 LG 电视；兼容的 iPhone 则从控制中心用 AirPlay 镜像。两条路径分别检查发送端和电视型号。 [LG 屏幕共享说明](https://www.lg.com/us/support/help-library/lg-tv-smartphone-connection-i-want-to-mirror-my-smartphone-screens-on-my-tv-webos-CT10000030-20154861548663)
