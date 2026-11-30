# Kotlin Flow 与 Sequence

应在何时用惰性遍历，何时用可挂起的数据流？如果数据流进入 Android UI，还要明确谁启动上游、页面不可见时何时停止订阅，以及未订阅时是否允许丢失更新。

## 冷流与共享流

`flow { ... }` 定义冷流，每个收集者触发自己的上游。生产者 `emit`，中间操作如 `map`、`filter` 转换或筛选值，消费者用 `collect` 接收。与一次性交付整个 List 相比，Flow 可以随着上游发射逐项消费。需要共享上游时还要选择作用域和启动策略。

- `StateFlow` 保存一个当前值，适合可重建的 UI 状态。新收集者先获得当前值，更新按相等性合并，慢收集者可能跳过中间值。
- `SharedFlow` 可以向多个订阅者广播，`replay`、额外缓冲和溢出行为是配置问题。默认无 replay 时，订阅之前的发射不会补发给未来订阅者。在没有订阅者时，额外缓冲无法替代 replay。一次性动作是否必须送达、是否可重放，要按具体业务约定。[Android StateFlow 与 SharedFlow](https://developer.android.com/kotlin/flow/stateflow-and-sharedflow) · [SharedFlow API](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-shared-flow/)。

## 选择操作符与生命周期

列表映射为首个已连接设备可用 `map` 配合 `firstOrNull`。用 `combine` 汇总 Wi‑Fi 和设备列表时，两路都发过值后再按各自最新值计算。用 `merge` 汇流时，各来源的值分别到达，不做配对。用 `flatMapLatest` 按状态切换到新的超时流时，新值会取消此前子流，例如重启一个 15 秒的可取消计时。用 `debounce` 过滤随后很快被新值替代的输入，适合等待输入停止后再处理。[combine](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/combine.html) · [flatMapLatest](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/flat-map-latest.html)。

`stateIn` 可以在指定 scope 共享一个上游，并提供初始状态。`SharingStarted.Eagerly` 创建共享时启动，作用域取消时结束。绑定 `viewModelScope` 的任务随 ViewModel 清除而取消，页面订阅还要跟随自己的生命周期。Compose 收集 UI 状态可用 `collectAsStateWithLifecycle()`；View 页面可在 `repeatOnLifecycle` 的块中收集。原摘录提到 ConnectViewModel、devices、刷新和超时逻辑，库内缺少其实现与日志，上述用法只作为机制示例，项目行为待核对。[Android 生命周期与协程](https://developer.android.com/topic/libraries/architecture/coroutines)。

## Sequence 的惰性与内存

Sequence 在迭代时生成或转换元素，`map`、`filter`、`take` 的组合可以避免建立每一步的中间集合，也可能提前停止。生成器、迭代器和被捕获的输入仍会占用内存，`sorted` 等有状态操作会缓冲数据，`toList()` 会把结果收集进列表。何时回收仍取决于对象是否可达。对少量元素或简单操作，惰性包装也可能抵消收益，按实际工作负载比较时间和额外内存。[Kotlin Sequence 官方指南](https://kotlinlang.org/docs/sequences.html)。

核对日期 2026-11-30。协程作用域基础见 [[概念与机制/并发/Kotlin协程基础]]。
