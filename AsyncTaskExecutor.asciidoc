Reactor contains a couple implementations of Spring's `AsyncTaskExecutor` interface [1]. The goal of these components is to provide a scalable and predictable executor for arbitrary `Runnable` tasks that can scale to enormously high loads beyond what a traditional `ThreadPoolExecutor` is capable of handling. Using these `TaskExecutor` implementations in preference to the standard Spring TaskExecutors will yield significantly higher overall throughput at high loads, but maybe more importantly, a predictable and small heap usage as task scale from thousands to millions.

### Usage

To use a single-threaded `RingBufferAsyncTaskExecutor` and get the highest possible throughput, set up a bean in your configuration:

```java
@Configuration
@EnableReactor
public class AppConfig {

  public AsyncTaskExecutor singleThreadAsyncTaskExecutor(Environment env) {
    return new RingBufferAsyncTaskExecutor(env)
        .setName("ringBufferExecutor")
        .setBacklog(2048)
        .setProducerType(ProducerType.SINGLE)
        .setWaitStrategy(new YieldingWaitStrategy());
  }

}
```

Every component that uses this shared `TaskExecutor` will dispatch tasks to the exact same thread in the internal `RingBuffer`. Using the `ProducerType.SINGLE` ensures the highest possible throughput but requires the component that is submitting tasks to be single-threaded. If that's not the case and tasks are being dispatched into this executor from multiple threads, then leave these configuration options off and take the default, which is `ProducerType.MULTI`.

### Multi-threaded RingBuffer Usage

To configure a `ThreadPoolExecutor` replacement that uses multiple threads, the configuration of the `WorkQueueAsyncTaskExecutor` is identical to the above with the exception of being able to specify the number of threads to be used as event handlers.

```java
@Configuration
@EnableReactor
public class AppConfig {

  public AsyncTaskExecutor workQueueAsyncTaskExecutor(Environment env) {
    return new WorkQueueAsyncTaskExecutor(env)
        .setName("workQueueExecutor")
        .setBacklog(2048)
        .setThreads(4)
        .setProducerType(ProducerType.SINGLE)
        .setWaitStrategy(new YieldingWaitStrategy());
  }

}
```

By default, a `WorkQueueAsyncTaskExecutor` will be configured with a thread count equal to the number of processors in the machine.

***
[1] - [AsyncTaskExecutor Javadoc](http://docs.spring.io/spring/docs/4.0.x/javadoc-api/index.html?org/springframework/core/task/AsyncTaskExecutor.html)