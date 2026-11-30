# Toast 与 Snackbar 参考资料

原摘录第 428–442 行记录了美团关于 Toast 显示、旧版窗口异常和 Snackbar 替代设计的文章，摘要处留空。文章记录的是该团队 2018 年的实现环境。[美团技术团队原文](https://tech.meituan.com/2018/03/29/toast-snackbar-replace.html)。

查当前行为时，先确认应用前后台状态、系统版本和目标 API。Android 官方把前台且需要用户操作的反馈指向 Snackbar，把后台且需要用户处理的信息指向通知。目标 API 31 及以上的文本 Toast 最多两行，并显示应用图标。核对日期 2026-11-30。[Android Toast 指南](https://developer.android.com/guide/topics/ui/notifiers/toasts)。
