1、在Java程序中，JVM负责线程的调度。线程调度是指按照特定的机制为多个线程分配CPU的使用权。调度的模式有两种：分时调度和抢占式调度。分时调度是所有线程轮流获得CPU使用权，并平均分配每个线程占用CPU的时间；抢占式调度是根据线程的优先级别来获取CPU的使用权。JVM的线程调度模式采用了抢占式模式。

2、Thread类实际上也是实现了Runnable接口的类。在启动的多线程的时候，需要先通过Thread类的构造方法Thread(Runnable target) 构造出对象，然后调用Thread对象的start()方法来运行多线程代码。实际上所有的多线程代码都是通过运行Thread的start()方法来运行的。因此，不管是扩展Thread类还是实现Runnable接口来实现多线程，最终还是通过Thread的对象的API来控制线程的，熟悉Thread类的API是进行多线程编程的基础。

3、Java多线程涉及到2个问题，一个是线程的调度，另一个是线程的同步。

4、线程的状态有：new、runnable、running、waiting、timed_waiting、blocked、dead。
* 当执行new Thread(Runnable r)后，新创建出来的线程处于new状态，这种线程不可能执行。
* 当执行thread.start()后，线程处于runnable状态，这种情况下只要得到CPU，就可以开始执行了。
* runnable状态的线程，会接受JVM的调度，进入running状态，但是具体何时会进入这个状态，是随机不可知的。
 
running状态中的线程最为复杂，可能会进入runnable、waiting、timed_waiting、blocked、dead状态：  
* 如果CPU调度给了别的线程，或者执行了Thread.yield()方法，则进入runnable状态，但是也有可能立刻又进入running状态。  
* 如果执行了Thread.sleep(long)，或者thread.join(long)，或者在锁对象上调用object.wait(long)方法，则会进入timed_waiting状态。  
* 如果执行了thread.join()，或者在锁对象上调用了object.wait()方法，则会进入waiting状态。  
* 如果进入了同步方法或者同步代码块，没有获取锁对象的话，则会进入blocked状态。  
* 处于waiting状态中的线程，如果是因为thread.join()方法进入等待的话，在目标thread执行完毕之后，会回到runnable状态；如果是因为object.wait()方法进入等待的话，在锁对象执行object.notify()或者object.notifyAll()之后会回到runnable状态。
* 处于timed_waiting状态中的线程，和waiting状态中的差不多，只不过是设定时间到了，就会回到runnable状态。
* 处于blocked状态中的线程，只有获取了锁之后，才会脱离阻塞状态。当线程执行完毕，或者抛出了未捕获的异常之后，会进入dead状态，该线程结束。  

5、当线程池中线程都具有相同的优先级，调度程序的JVM实现自由选择它喜欢的线程。这时候调度程序的操作有两种可能：一是选择一个线程运行，直到它阻塞或者运行完成为止。二是时间分片，为池内的每个线程提供均等的运行机会。  

6、设置线程的优先级：线程默认的优先级是创建它的执行线程的优先级。可以更改线程的优先级。JVM从不会改变一个线程的优先级。然而，1-10之间的值是没有保证的。一些JVM可能不能识别10个不同的值，而将这些优先级进行每两个或多个合并，变成少于10个的优先级，则两个或多个优先级的线程可能被映射为一个优先级。  

7、Thread.yield()方法作用是：暂停当前正在执行的线程对象，并执行其他线程。yield()应该做的是让当前运行线程回到可运行状态，以允许具有相同优先级的其他线程获得运行机会。因此，使用yield()的目的是让相同优先级的线程之间能适当的轮转执行。但是，实际中无法保证yield()达到让步目的，因为让步的线程还有可能被线程调度程序再次选中。结论：yield()从未导致线程转到等待/睡眠/阻塞状态。在大多数情况下，yield()将导致线程从运行状态转到可运行状态，但有可能没有效果。  

8、另一个问题是线程的同步，这个我感觉比调度更加复杂一些。Java中每个对象都有一个“内置锁”，也有一个内置的“线程表”。当程序运行到非静态的synchronized方法上时，会获得与正在执行代码类的当前实例（this实例）有关的锁；当运行到同步代码块时，获得与声明的对象有关的锁。释放锁是指持锁线程退出了synchronized方法或代码块。当程序运行到synchronized同步方法或代码块时对象锁才起作用。一个对象只有一个锁。所以，如果一个线程获得该锁，就没有其他线程可以获得锁，直到第一个线程释放（或返回）锁。这也意味着任何其他线程都不能进入该对象上的synchronized方法或代码块，直到该锁被释放。  

9、当提到同步（锁定）时，应该清楚是在哪个对象上同步（锁定）？ 
 
10、关于这3个方法，有一个关键问题是：

`    obj.wait()`  
`    obj.notify()`  
`    obj.notifyAll()`  


`
    public class ThreadA {
    }
`


`public class ThreadA {`

    `public static void main(String[] args) {`
        `ThreadB b = new ThreadB(); // ThreadB status: new`
        `b.start(); // ThreadB status: runnable`
        `synchronized (b) {`
            `try {`
                `System.out.println("等待对象b完成计算。。。");`
                `b.wait(); // ThreadB status: running`
            `} catch (InterruptedException e) {`
                `e.printStackTrace();`
            `}`

            `System.out.println("b对象计算的总和是：" + b.total);`
        `}`
    `}`
`}`

`public class ThreadB extends Thread {`
    `int total;`

    `public void run() {`
        `synchronized (this) {`
            `for (int i = 0; i < 101; i++) {`
                `total += i;`
            `}`

            `notifyAll();`

            `try {`
                `System.out.println("我要睡了");`
                `Thread.sleep(60000);`
            `} catch (InterruptedException e) {`
                `e.printStackTrace();`
            `}`
        `}`
    `}`
`}`