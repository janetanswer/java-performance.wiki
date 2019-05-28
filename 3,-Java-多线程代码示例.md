# 2. 创建线程
Java使用Thread类代表线程，所有的线程对象都必须是Thread类或者其子类的实例。可以用以下方式来创建线程：
## 1.1 继承 java.lang.Thread 类创建线程
+ 定义Thread类的子类，并重写该类的run()方法，该方法的方法体就是线程需要完成的任务，run()方法也称为线程执行体。  
+ 创建Thread子类的实例，也就是创建了线程对象。  
+ 启动线程，即调用线程的start()方法。
  
代码示例：
> public class MyThread extends Thread{  
>　　public void run(){//重写run()方法}  
> }

> public class Main {  
>　　public static void main(String[] args){  
>　　　　new MyThread().start();//创建并启动线程  
>　　}  
>}  


## 1.2 实现 java.lang.Runnable 接口创建线程
+ 定义Runnable接口的实现类，一样要重写run()方法，这个run（）方法和Thread中的run()方法一样是线程的执行体。  
+ 创建Runnable实现类的实例，并用这个实例作为Thread的target来创建Thread对象，这个Thread对象才是真正的线程对象。  
+ 第三步依然是通过调用线程对象的start()方法来启动线程。  

代码示例：
> public class MyThread2 implements Runnable {//实现Runnable接口  
> 　　public void run(){  
>　　//重写run方法  
>　　}  
> }

> public class Main {  
> 　　public static void main(String[] args){  
>　　　　//创建并启动线程  
>　　　　MyThread2 myThread=new MyThread2();  
>　　　　Thread thread=new Thread(myThread);  
>　　　　thread().start();  
>　　　　//或者    new Thread(new MyThread2()).start();  
>　　}  
>}


## 1.3 FutureTask
**使用继承Thread或者实现Runnable接口都无法在执行完任务后获取执行结果，如果需要获取执行结果，必须通过共享变量或者线程通信的方式，使用起来比较麻烦。在Java1.5开始，提供了Callable和Future,可以再任务执行完毕之后得到任务执行结果。**  

**java.util.concurrent.Callable<V>接口**和Runnable接口相似，Callable接口提供了一个call()方法作为线程执行体。与Runnable接口不同的是：  
+ call()方法可以有返回值,Callable是一个泛型接口，call()返回的类型就是类定义时指定的类型。  
+ call()方法可以声明抛出异常 
+ Callable一般与executors联合在一起，在任务完成时可立刻获得一个更新了的Future。

**java.util.concurrent.Future接口**就是对于具体的Runnable或者Callable任务的执行结果进行取消、查询是否完成、获取结果。  
它定义了5个方法，用于判断任务是否完成、中断任务、获取任务执行结果：  
+ boolean cancel(boolean mayInterruptInRunning) 取消一个任务，并返回取消结果。参数表示是否中断线程。  
+ boolean isCancelled() 判断任务是否被取消。  
+ Boolean isDone() 　　 判断当前任务是否执行完毕，包括正常执行完毕、执行异常或者任务取消。  
+ V get() 获取任务执行结果，**任务结束之前会阻塞**。  
+ V get(long timeout, TimeUnit unit) 在指定时间内尝试获取执行结果。若超时则抛出超时异常。    

**java.util.concurrent.FutureTask<V>**
这个类是Future的实现，
类图如下:  
![FutureTask继承关系.png](https://github.com/janetanswer/java-performance/blob/master/images/FutureTask%E7%BB%A7%E6%89%BF%E5%85%B3%E7%B3%BB.png) 

FutureTask状态变化有如下4种情况：  
+ NEW -> COMPLETING -> NORMAL   ---------------------------------------  正常执行结束的流程
+ NEW -> COMPLETING -> EXCEPTIONAL  ---------------------执行过程中出现异常的流程
+ NEW -> CANCELLED -------------------------------------------被取消，即调用了cancel(false)
+ NEW -> INTERRUPTING -> INTERRUPTED  -------------被中断，即调用了cancel(true)


### FutureTask+Thread  
[FutureTaskExample](https://github.com/janetanswer/java-performance/blob/master/demo-async/src/main/java/demo/async/futureTask/FutureTaskExample.java)

### FutureTask+ExecutorService(线程池)
[FutureTaskExample2](https://github.com/janetanswer/java-performance/blob/master/demo-async/src/main/java/demo/async/futureTask/FutureTaskExample2.java)


## 1.4 @Async
Spring中用@Async注解标记的方法，称为异步方法，它会在调用方的当前线程之外的独立的线程中执行，其实就相当于我们自己new Thread(()-> System.out.println("hello world !"))这样在另一个线程中去执行相应的业务逻辑。  

@Async注解使用条件：
+ @Async注解一般用在类的方法上，如果用在类上，那么这个类所有的方法都是异步执行的；
+ 所使用的@Async注解方法的类对象应该是Spring容器管理的bean对象；
+ 调用异步方法类上需要配置上注解@EnableAsync



# 1. 任务执行(TaskExecution)和线程
**任务执行**：来设计应用程序结构时，第一步就是要找出清晰的任务边界。在理想情况下，各个任务之间是相互独立的：任务并不依赖于其它任务的状态、结果或者边界效应。独立性有助于实现并发，因为如果存在足够多的处理资源，那么这些独立的任务都可以并行执行。每项任务还应该表示应用程序的一小部分处理能力。  

**线程**：线程是使任务异步执行的机制。  

在Java类库中，任务执行的主要抽象不是Thread，而是Executor.
> public interface Executor {  
&nbsp;&nbsp;&nbsp;&nbsp;void execute(Runnable command)  
}  
  
虽然Executor是个简单的接口，但它却为灵活且强大的异步任务执行框架提供了基础，该框架能支持多种不同类型的任务执行策略。它提供了一种标准的方法将任务的提交过程与执行过程解耦开，并用Runnable来表示任务。java.util.concurrent提供了一种灵活的线程池实现做为Executor框架的一部分。

基于Executor的Web服务器实例：  
![6-4-基于线程池的Web服务器.png](https://github.com/janetanswer/java-performance/blob/master/images/6-4-%E5%9F%BA%E4%BA%8E%E7%BA%BF%E7%A8%8B%E6%B1%A0%E7%9A%84Web%E6%9C%8D%E5%8A%A1%E5%99%A8.png)  
通过使用Executor,将请求处理任务的提交与任务的实际执行解耦开，并且只需要采用另外一种不同的Executor实现，就可以改变服务器的行为。改变Executor实现或者配置所带来的影响要远远小于改变任务提交方式带来的影响。





# 2 线程池
**Q: 为什么要使用线程池**     
+ 在正常的负载下，服务器应用程序应该同时表现出良好的吞吐量和快速的响应性。所以一般来说，是要将任务处理过程从主线程中分离出来，使得主线程能够更快地重新等待下一个到来的连接，提高响应性。不同的任务交给不同的子线程去处理，使得程序的吞吐量将得到提高。需要注意的是任务处理的代码必须是线程安全的。  
+ 但是线程本身的创建和销毁都是有代价的，活跃的线程会消耗系统资源，特别是内存，给垃圾回收器带来压力。如果已经拥有足够多的线程使得所有CPU保持忙碌状态，那么再创建更多的线程反而会降低性能。
+ 在可创建线程的数量上也存在一个限制。这个限制值将随着平台的不同而不同，并且受多个因素制约，包括JVM的启动参数、Thread构造函数中请求的大小，以及底层操作系统对线程的限制。如果破坏了这些限制，很可能抛出OutOfMemoryError异常，这种错误是很难恢复的，更可靠的办法是通过构造程序来避免超出这些限制。


**Q：一个应用程序应该开启多少线程？**
+ 太多的线程会占用太多的内存

**Q：任务执行策略？（线程池怎么配置？）**


