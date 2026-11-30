# Views 与 Compose 的布局和字体

从 Views 转到 Compose 时，哪些资源可以继续用，状态更新和字体设置又在哪里做？

## 布局与状态

View 的 XML 布局负责描述初始结构。界面事件发生后，通常由代码更新已有 View 的属性，也可以借助数据绑定等方式表达状态。Compose 用可组合函数根据当前状态描述界面，框架在观察到相关状态变化后安排重组。先找状态的来源与去向，再选择互操作或迁移范围。[Android Developers 的 Compose 思维模型](https://developer.android.com/develop/ui/compose/mental-model)。

## Fonts 资源与主题

- 在 `res/font/` 存放字体文件。多款字体组成同一家族时，用字体资源 XML 的 `font-family` 将文件和 normal/italic、400/700 等样式与字重对应起来。View 布局或样式可以用 `fontFamily` 引用该资源，并通过文本样式选择字重或斜体。主题可为一组组件提供默认字体，实际效果还受组件样式和局部覆盖影响。[Android Fonts in XML](https://developer.android.com/develop/ui/views/text-and-emoji/fonts-in-xml)。
- View 代码可用 `ResourcesCompat.getFont` 加载资源后设置 Typeface。对于必须保存在 `assets/fonts` 的文件，可通过 `Typeface.createFromAsset` 加载，路径相对于 assets 根目录。[ResourcesCompat](https://developer.android.com/reference/androidx/core/content/res/ResourcesCompat) · [Typeface](https://developer.android.com/reference/android/graphics/Typeface)。
- Compose 中以 `FontFamily` 聚合同一家族的多个 `Font`。使用 `R.font` 的构造方式读取资源字体。按当前组件设置字体，或在 Material 主题的 Typography 集中配置。[Compose 字体指南](https://developer.android.com/develop/ui/compose/text/fonts)。

核对日期 2026-11-30。原件第 656–784 行含 XML、Java 和 Compose 草稿。保留在原件，依赖真实资源名称、控件和主题，待项目编译与真机核对。原 Compose 的“从 assets 加载”示例仍使用 `R.font`，应理解为资源加载。
