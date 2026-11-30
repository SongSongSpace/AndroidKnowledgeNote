# JVM 文本解析与字符串截取

先判断需求是格式匹配、解析结构化字段，还是截取字符串。把日期或 URI 交给相应解析器，正则适用于已明确的字段约束。以下按 JVM API 核对于 2026-11-30。

## 日期字段

原摘录仅列年、月、日、时、分、秒、毫秒。Java `DateTimeFormatter` 的 `uuuu-MM-dd HH:mm:ss.SSS` 分别表达这些字段，`MM` 是月，`mm` 是分，`HH` 是 24 小时小时值，`SSS` 是秒的小数部分三位。模式大小写有意义。跨系统交换时还要约定时区或偏移、Locale、输入格式及解析严格度，持续时间另外选 `Duration` 等类型。原摘录未给出具体输入输出契约。[Java 25 DateTimeFormatter](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/format/DateTimeFormatter.html)。

## JVM 正则表达式

- `.` 默认匹配单个非行终止字符。默认模式下 `\d` 对应 ASCII 数字，`\w` 对应 ASCII 字母、数字及下划线，`\s` 匹配一组空白字符。Unicode 字符类选项会改变这些缩写的集合。
- `^` 和 `$` 是边界，开启 multiline 后可以按行匹配，默认结束锚点也可以位于末尾行终止符之前。校验整个字段时使用完整匹配 API。
- `*`、`+`、`?`、`{n}` 表达零次以上、至少一次、零或一次、恰好 n 次。例 `colou?r` 接受两种拼写。
- 字符类 `[aeiou]` 匹配列出的元音之一，`[a-zA-Z]` 是 ASCII 字母，`[^0-9]` 排除 ASCII 数字。分组 `(ab)+` 重复整个组，`(\d{3})-(\d{4})` 可分别捕获两组数字。
- `cat|dog` 选择分支，`gr(a|e)y` 在组内选择。正则层的 `\.`、`\*`、`\\` 匹配字面点、星号和反斜杠。在普通 Java 或 Kotlin 字符串字面量里还需要对反斜杠做字符串层转义。
- 原稿的 `\w+@\w+\.\w+` 只能说明字符类如何组合，无法覆盖含加号、连字符或多级域的邮箱，也无法判断邮箱可投递。

语法见 [Java 25 Pattern](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/regex/Pattern.html)。

## 解析 URL 字段

原稿有两个待核对示例。正则版先 trim，枚举五种 scheme，并要求点分主机和可选路径，遗漏端口、IPv6、无路径查询等常见形式。第二版把 trim 后的输入传给 `URL`，用 scheme 白名单和构造异常判断。scheme 受运行时协议处理器影响，`file` 表示本地文件语义，Java SE 的 `URL` 构造器自 20 起弃用。两份原代码保留并明确待核对。

若需求只是接收 HTTP(S) 输入，先按业务约定处理空白，再解析 URI，并检查是否为分层 URI、scheme 是否允许、主机和端口是否符合业务约定。语法检查与服务可达性是不同任务。Android 与具体 JVM 的解析实现需用目标版本和边界输入验证。[Java 25 URI](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/net/URI.html) · [Java 25 URL](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/net/URL.html)。

## substring 的历史实现

比较 OpenJDK 6 和 8u 源码。OpenJDK 6 的部分截取可以创建新的 String 包装对象，同时通过 offset 和 count 共享原 char 数组。只保留一个短子串也可能让整块大数组持续可达。8u 的部分截取走复制范围的构造器，完整范围直接返回原对象。对象分配和底层存储属于实现细节，分析具体运行时的内存时应确认版本。此处以两个已核对的版本说明机制，不据此推定 Android 或所有 JDK 版本的实现。[OpenJDK 6](https://raw.githubusercontent.com/openjdk/jdk6/master/jdk/src/share/classes/java/lang/String.java) · [OpenJDK 8u](https://raw.githubusercontent.com/openjdk/jdk8u/master/jdk/src/share/classes/java/lang/String.java)。
