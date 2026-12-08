# Apple TV

## 发现

在同一局域网内，可通过 Bonjour（mDNS + DNS-SD）浏览 AirPlay 服务。Android 端可用 `NsdManager` 浏览 `_airplay._tcp`，查音频服务时也可以单独浏览 `_raop._tcp`，再解析服务地址和端口。在设备上实际投送时，从支持 AirPlay 的应用或 iPhone 的「屏幕镜像」列表中选择 Apple TV。 [Android 网络服务发现](https://developer.android.com/reference/android/net/nsd/NsdManager) · [AirPlay 服务发现观察记录](https://github.com/FDH2/UxPlay/wiki/AirPlay2) [Apple Bonjour 文档](https://developer.apple.com/bonjour/) · [Apple AirPlay 使用说明](https://support.apple.com/en-sg/102661)

## 投屏

在支持 AirPlay 的应用里打开视频，点 AirPlay 并选择 Apple TV，按需要输入电视上显示的验证码。[[AirPlay 接收端拿到媒体后，怎么播放？|接收端播放流程]] [Apple AirPlay 使用说明](https://support.apple.com/en-sg/102661)

## 镜像

在 iPhone 或 iPad 的控制中心打开「屏幕镜像」，选择 Apple TV。如果电视显示验证码，就在手机上输入。[[AirPlay 屏幕镜像时，两端怎样确定传什么？|镜像会话与媒体格式]] [Apple AirPlay 使用说明](https://support.apple.com/en-sg/102661)
