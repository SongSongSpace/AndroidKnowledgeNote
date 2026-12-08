# Kotlin 协程基础

设备搜索要等网络回包。使用支持挂起的 API 时，这段协程可以先暂停，线程可以去做其他工作，回包后协程再从暂停处继续。调度器决定代码在哪里运行，恢复后也可能换一条线程。普通阻塞调用仍会占住执行它的线程，给函数加上 `suspend` 不会改变这一点。 [Kotlin 协程基础](https://kotlinlang.org/docs/coroutines-basics.html)

## 怎样开始工作和等待结果？

- **`launch`** 启动子协程，返回 `Job`。可以用 `join()` 挂起等待完成，或用 `cancel()` 请求取消。
- **`async`** 启动需要返回值的子协程，返回 `Deferred<T>`。`await()` 挂起等待结果，也会把任务失败抛给调用方。几项独立工作可以先各自 `async`，再等待结果。
- **`withContext`** 在更新后的协程上下文里执行一段工作，调用方等这段工作完成再继续。需要为一次阻塞 I/O 选择 `Dispatchers.IO` 时，可以用它安排执行并取回结果。
- **`coroutineScope`** 为这一组工作建立作用域，所有子任务结束后才返回。**`runBlocking`** 同样会等内部工作结束，同时会阻塞调用线程，适合示例里的 `main` 这类阻塞入口。 [Kotlin 协程基础](https://kotlinlang.org/docs/coroutines-basics.html) · [withContext 文档](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/with-context.html)

如果两路搜索能独立执行，可以先启动两个 `async`，再等待结果。若第二项必须用第一项的结果，直接顺序调用两个挂起函数即可。完整对比见 [[同步、异步、串行与并发]]。

## 用户退出后，谁来结束任务？

让两路搜索从负责本次操作的作用域启动，取消父任务时，取消会传给子任务。普通 `coroutineScope` 中，一个子任务以非取消异常失败，会取消同组其他任务；如果两路搜索允许独立失败，需要为失败选择能保留另一条路径的处理方式。 [Kotlin 协程异常处理](https://kotlinlang.org/docs/exception-handling.html)

取消需要任务配合。可取消的挂起 API 会响应取消，长时间执行的计算可用 `ensureActive()` 检查。对于单独运行的 SDK 搜索或回调监听，持有者还要按该接口的约定停止搜索、解除监听。用 `finally` 释放自己取得的资源；捕获到 `CancellationException` 时继续向上传递。 [Kotlin 协程取消与超时](https://kotlinlang.org/docs/cancellation-and-timeouts.html)
