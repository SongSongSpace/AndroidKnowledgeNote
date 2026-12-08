# Java 线程池

连续提交几项工作时，每次都创建线程会增加开销，任务太多时还可能耗尽资源。线程池复用工作线程，并通过线程数、队列和拒绝策略控制开销。调用方只需定义任务，执行器负责安排工作。 [ThreadPoolExecutor 文档](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html)

## 怎么提交任务和取结果？

- `Executor.execute(Runnable)` 提交一项工作，接口没有返回结果句柄。具体在哪个线程执行，由执行器决定。
- `ExecutorService.submit(...)` 接受 `Runnable` 或 `Callable`，返回 `Future`。需要返回值时用 `Callable`。结果未就绪时，`Future.get()` 会阻塞调用线程，任务失败时会抛出包装了原因的 `ExecutionException`。可用 `cancel(true)` 请求取消并尝试中断正在执行任务的线程。 [ExecutorService 文档](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ExecutorService.html) · [Future 文档](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/Future.html)

## 提交后，任务先去哪儿？

以运行中的 `ThreadPoolExecutor` 为例，正常提交时依次判断：

1. 工作线程数低于 `corePoolSize`，就尝试创建工作线程执行新任务。
2. 达到核心线程数后，先尝试把任务放入 `workQueue`。
3. 队列无法接收任务时，尝试扩容，最多到 `maximumPoolSize`。
4. 队列和线程都无法接收任务时，交给拒绝策略。线程池关闭后也会拒绝新任务。

假设核心线程数为 1、最大线程数为 2、队列只能放 1 项，并且任务期间没有空闲线程。A 占用核心线程，B 入队，C 由新增的线程直接执行，D 触发拒绝策略。C 可以先于 B 开始，因为 C 走的是新线程这条路径。队列内部的顺序则取决于队列本身。

`threadFactory` 决定工作线程怎样创建。默认按需启动核心线程；可用 `prestartAllCoreThreads()` 提前启动。超过核心数量的空闲线程达到 `keepAliveTime` 后可被回收，时间单位由 `unit` 指定。开启 `allowCoreThreadTimeOut` 后，核心线程也可以超时回收。 [ThreadPoolExecutor 文档](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html)

## 队列满了怎么办？

- **AbortPolicy**，抛出 `RejectedExecutionException`，让提交方明确知道任务未被接收，再决定是否重试或补偿。
- **CallerRunsPolicy**，池仍在运行时，由提交线程执行任务，提交者因此放慢。池已关闭时会丢弃任务。提交线程如果是界面线程，这次执行就会占用界面线程。
- **DiscardPolicy**，静默丢弃这次提交。只有允许这项工作丢失时才适用。
- **DiscardOldestPolicy**，池仍在运行时移除队首任务，再尝试提交。队首是什么取决于队列排序。用 `submit` 配合会丢弃任务的策略时，要特别处理对应的 `Future`，否则等待方可能一直等不到完成。 [ThreadPoolExecutor 文档](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html)

## 怎么选队列和线程数？

- **无界队列**会吸收积压，正常情况下不会因为排队而扩容到核心线程数以上。`Executors.newFixedThreadPool` 和 `newSingleThreadExecutor` 适合演示执行方式，持续高负载的入口需要评估队列积压。
- **有界队列**限制等待任务数。队列满后能继续扩几个线程、之后如何拒绝，应结合服务能承受的并发量设定。
- **SynchronousQueue** 没有存储容量。提交时需要有线程接手，否则走新增线程或拒绝的路径。

自建线程池的持有者负责关闭它。`shutdown()` 停止接收新任务，已提交任务可以做完；`shutdownNow()` 返回尚未开始的任务，并尝试中断正在执行的任务。 [Executors 文档](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Executors.html) · [ExecutorService 文档](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ExecutorService.html)
