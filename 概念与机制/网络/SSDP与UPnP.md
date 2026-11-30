# SSDP 与 UPnP

为什么收到了 SSDP 的 200 响应，应用还不知道设备能不能投屏？SSDP 只完成 UPnP 的发现阶段，返回设备或服务的标识和描述地址。可执行的服务动作还要从 XML 描述与服务规范核对。核对日期 2026-11-30。[OCF UPnP Device Architecture 2.0](https://openconnectivity.org/upnp-specs/UPnP-arch-DeviceArchitecture-v2.0-20200417.pdf)。

## 从发现到服务

UPnP 设备先寻址（例如 DHCP 或自动配置本地地址）。控制点经 SSDP 发现，按 `LOCATION` 获取描述 XML，继续查服务列表、控制端点和事件订阅端点。以 UPnP 架构为例，SOAP 用于动作调用，GENA 用于事件，某些设备另提供展示页。这个架构可以用于电视、路由器网关、打印机或家居设备，但各设备仍需公布对应服务，端口映射也要求网关提供相应服务。

## 主动搜索与被动公告

IPv4 的 SSDP 组播地址是 `239.255.255.250:1900`，以下从同一可达网络上的控制点观察。

- **主动搜索。** 控制点向保留组发送 UDP `M-SEARCH`。头部 `MAN: "ssdp:discover"` 表示搜索，`ST` 选择搜索目标，例如 `upnp:rootdevice`，`MX` 表示设备对组播搜索延迟响应的时间窗口。报文用 CRLF，最后有空行。UPnP 2.0 也定义了向已知设备发起的单播搜索。
- **搜索响应。** 匹配设备向请求的源地址和端口单播 UDP 响应，起始行使用 HTTP 风格的 `HTTP/1.1 200 OK`，并返回 `ST`、`USN`、`LOCATION`、`CACHE-CONTROL` 等。真正取设备描述时才向该 URL 发起 HTTP 请求。
- **被动公告。** 设备向组播组发送 `NOTIFY`，通过 `NTS` 区分 `ssdp:alive`、`ssdp:byebye`、`ssdp:update`。设备突然断电时可能收不到离线公告，按缓存有效期清理。去重时考虑同一设备可能有多条设备与服务公告。

## Android 观察顺序

用 `DatagramSocket` 等收发搜索和单播响应。要被动接收 Wi‑Fi 组播，应确认加入组播组、绑定的网络接口及 Wi‑Fi 过滤行为。需要 `WifiManager.MulticastLock` 时声明 `CHANGE_WIFI_MULTICAST_STATE`，在接收范围内持有并于取消或关闭时释放。该锁控制 Wi‑Fi 组播过滤，单播搜索响应不因此变为组播。检查客户端隔离、网络权限和描述 URL 可达性。原组播锁示例的目标设备行为待核对。[Android 权限参考](https://developer.android.com/reference/android/Manifest.permission#CHANGE_WIFI_MULTICAST_STATE)。

设备发现客户端案例见 [[项目与产品/开源项目/Lighthouse局域网设备搜索库]]。若搜索结果要展示在界面，可继续查 [[项目与产品/开源项目/AndroidSearchView官方示例]]。
