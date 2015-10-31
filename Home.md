# 1. jvm相关

## 1.1. [FinallyNotExecute](https://github.com/bocai3030/java-basic/blob/master/src/test/java/com/bocai/jb/jvm/TestJvm.java)

什么时候finally中的代码不会执行？在jvm退出后。

# 2. 并发

## 2.1. [synchronized CAS ReentrantLock性能对比](https://github.com/bocai3030/java-basic/blob/master/src/test/java/com/bocai/jb/concurrent/TestCas.java)

本机测试结果如下：

>normal ++int 10000 times cost 45 ms from 1444826022488 to 1444826022533, value is 10000
>AtomicInteger cas 10000 times cost 38 ms from 1444826022534 to 1444826022572, atomicInteger is 10000
>ReentrantLock 10000 times cost 37 ms from 1444826022573 to 1444826022610, value is 10000

>normal ++int 100000 times cost 72 ms from 1444826022611 to 1444826022683, value is 100000
>AtomicInteger cas 100000 times cost 40 ms from 1444826022683 to 1444826022723, atomicInteger is 100000
>ReentrantLock 100000 times cost 28 ms from 1444826022723 to 1444826022751, value is 100000

>normal ++int 1000000 times cost 437 ms from 1444826022752 to 1444826023189, value is 1000000
>AtomicInteger cas 1000000 times cost 507 ms from 1444826023189 to 1444826023696, atomicInteger is 1000000
>ReentrantLock 1000000 times cost 254 ms from 1444826023696 to 1444826023950, value is 1000000

说明性能比较结果是：ReentrantLock > AtomicInteger > synchronized

## 2.2. [LockSupport.park/unpark使用示例](https://github.com/bocai3030/java-basic/blob/master/src/test/java/com/bocai/jb/concurrent/TestLock.java)

LockSupport的park和unpark方法的调用要成对调用。同时注意其文档说明：

>unpark method will unblock the given thread blocked on <tt>park</tt>,　or, if it is not blocked, cause the subsequent call to <tt>park</tt> not to block.

>park method will block current thread, returning when a balancing <tt>unpark</tt> occurs, or a balancing <tt>unpark</tt> has already occurred, or the thread is interrupted, or, if not absolute and time is not zero, the given time nanoseconds have elapsed, or if absolute, the given deadline in milliseconds since Epoch has passed, or spuriously (i.e., returning for no "reason")

unsafe.park底层的实现因操作系统而异，在linux上是调用的pthread_cond_wait函数。

# 3. [Five Singletons](https://github.com/bocai3030/java-basic/blob/master/src/test/java/com/bocai/jb/singleton/TestSingleton.java)

> I'm EagerInitializedSingleton, I'll create the instance even you may not use it.

> I'm LazyInitializedSingleton, compared to EagerInitializedSingleton, I'll create the instance when you use it the first time.
> However I'm not designed for situation with multiple threads.

> I'm ThreadSafeSingleton, compared to EagerInitializedSingleton, I can handle situation with multiple threads.
> I would like you to call me by getInstanceUsingDoubleLocking other than getInstance, which provides a better performance.

> I'm BillPughSingleton, compared to ThreadSafeSingleton, I cleverly dealt with the issue of synchronized or double checked locking

> I'm EnumSingleton. My flexibility is not enough, but I can prevent the damage of singleton from reflection.