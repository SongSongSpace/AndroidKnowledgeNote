# Android 开发速览

## 系统机制

- Android 启动后，应用进程怎样运行起来？[[源码-Android 核心机制与系统启动流程整理|系统启动流程]]
- 调用 `startActivity()` 后，启动请求怎样到达应用侧？[[源码-startActivity到handleLaunchActivity完整链路|Activity 启动链路]]
- 界面显示时，Window 承担什么职责？[[源码-Window概念笔记|Window]]

## 功能实现

**界面与交互**

- 怎样在页面里接入搜索框？[[UI-AndroidSearchView使用与实践|SearchView]]
- 调整弹窗的创建时机，避开页面动效。[[UI-弹窗延迟实例化躲避动效|弹窗延迟实例化]]

**数据与存储**

- 什么时候用 OkHttp 缓存响应，什么时候用 Room 保存数据？[[Android 应用怎么缓存数据]]
- 应用升级时迁移数据库。[[Android-数据库版本迁移|数据库版本迁移]]

**屏幕采集**

- 怎样通过 MediaProjection 采集手机屏幕？[[采集-Android抓屏方案技术总结|Android 抓屏]]

## 框架与设计

- Retrofit 怎样把接口注解转换成网络请求？[[网络-Retrofit核心原理与注解映射|Retrofit 注解映射]] · [[设计模式-代理模式|代理模式]]
- ARouter 为什么在获取单例时检查两次？[[设计模式-双重校验锁与ARouter实践|双重校验锁]]

## 调试与排障

- 用 ADB 查看设备和应用的运行情况。[[ADB-常用命令与调试实践|ADB 常用命令]]
- 应用出现 ANR 时，从哪里开始定位？[[Android-ANR 治理与排查|ANR 排查]]

## 发版

已有应用迭代或新包首次上架时，从这里进入。[[安卓打包上架速览]]

## 附录：待学清单

### 界面与交互

- [ ] 触摸事件怎样在父子 View 之间分发？遇到滑动冲突时怎么处理？
- [ ] Jetpack Compose 怎样用可组合函数描述界面？界面状态该由谁持有？
- [ ] 界面怎样适配折叠屏和平板？切换到暗黑模式时要调整哪些颜色？
- [ ] 怎样发现过度绘制或多余的布局层级？调整后怎么验证渲染性能？

### 基础

- [ ] Activity 有哪些启动模式？分别适用于什么场景？
- [ ] Handler 在什么情况下会造成内存泄漏？怎样避免？
- [ ] RecyclerView 怎样复用条目视图？各级缓存分别起什么作用？
- [ ] 自定义 View 时，什么情况下需要重写 `onMeasure()` 或 `onDraw()`？
- [ ] Java 泛型中，`<? extends T>` 与 `<? super T>` 有什么区别？
- [ ] HashMap 怎样存取数据？JDK 7 和 JDK 8 的实现有什么区别？
- [ ] 哪些情况会触发 ANR？怎样定位发生阻塞的位置？ [[Android-ANR 治理与排查|ANR 排查]]
- [ ] 系统什么时候调用 `onSaveInstanceState()`？用其中的 Bundle 保存大量数据有什么限制？
- [ ] Activity 因配置变更而重建时，ViewModel 为什么能保留数据？
- [ ] LiveData 为什么会向新观察者分发已有数据？处理一次性事件时该怎么办？
- [ ] Kotlin 协程中，`withContext` 和 `async` 搭配 `await` 的用法有什么区别？ [[Kotlin 协程基础#怎样开始工作和等待结果？|协程的启动与等待]]
- [ ] 做过哪些启动速度优化？怎样验证优化效果？

### 进阶

- [ ] 调用 View 的 `requestLayout()` 和 `invalidate()`，分别会触发哪些流程？
- [ ] LiveData 怎样感知生命周期？何时更新数据、何时通知观察者？
- [ ] OkHttp 怎样组织和执行拦截器？
- [ ] LeakCanary 怎样检测内存泄漏？Android 7.0 前后的差异体现在哪里？
- [ ] Java 线程池的核心参数怎样影响任务的执行和排队顺序？ [[Java 线程池#提交后，任务先去哪儿？|线程和队列]]
- [ ] ARouter 怎样完成模块间路由与通信？
