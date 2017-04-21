1、HashMap是如何处理冲突的?  
方案有很多种，最常用的是链地址法，即将所有关键字为同义词的记录存储在同一线性链表中，如下：  
![](https://segmentfault.com/img/bVMfns?w=570&h=460)  
HashMap是默认将元素插在链表尾的。

2、LinkedHashMap  
有个额外的链表将所有的Entry节点按插入顺序串连起来，因此在iterator时就遍历这个额外的链表。

3、ConcurrentHashMap（线程同步版本）  
为了保证同步性，在创建Entry链表的时候用cas，扩展链表的时候用synchronized。

    for (Node<K,V>[] tab = table;;) {
        Node<K,V> f; int n, i, fh;
        if (tab == null || (n = tab.length) == 0)
            tab = initTable();
        else if ((f = tabAt(tab, i = (n - 1) & hash)) == null) {
            if (casTabAt(tab, i, null, new Node<K,V>(hash, key, value, null)))
                break; // no lock when adding to empty bin
            }
        else if ((fh = f.hash) == MOVED)
            tab = helpTransfer(tab, f);
        else {
            V oldVal = null;
            synchronized (f) {
                if (tabAt(tab, i) == f) {
                    if (fh >= 0) {
                        ...
                    }
                }
            }
        }
    }

4、TreeMap  
内部存储为有序二叉树，这与HashMap是不一样的，iterator时先找到最左边的叶子节点，然后倒序遍历该二叉树。