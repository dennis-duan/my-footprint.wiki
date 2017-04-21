1、在Java程序中，JVM负责线程的调度。线程调度是指按照特定的机制为多个线程分配CPU的使用权。调度的模式有两种：分时调度和抢占式调度。分时调度是所有线程轮流获得CPU使用权，并平均分配每个线程占用CPU的时间；抢占式调度是根据线程的优先级别来获取CPU的使用权。JVM的线程调度模式采用了抢占式模式。  
2、Thread类实际上也是实现了Runnable接口的类。在启动的多线程的时候，需要先通过Thread类的构造方法Thread(Runnable target) 构造出对象，然后调用Thread对象的start()方法来运行多线程代码。实际上所有的多线程代码都是通过运行Thread的start()方法来运行的。因此，不管是扩展Thread类还是实现Runnable接口来实现多线程，最终还是通过Thread的对象的API来控制线程的，熟悉Thread类的API是进行多线程编程的基础。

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