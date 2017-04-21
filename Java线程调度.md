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