### 1.8
1. sizeCtl 含义
   - -1表示table正在初始化
   - -n表示有 n - 1个线程在扩容
   - 为正
      - 如果table没有初始化，表示表需要初始化的大小
      - 如果初始化完成，表示table容量，通常为table大小 * 0.75
2. put 函数 CAS+synchronized
   - 如果table 为空，初始化table tab = initTable();
   - 如果对应位置为空，cas加入到空节点地方，不容加锁, getObjectVolatile  得到节点，table 是volatile 但 table[i] 不是，每次可的最新数据， compareAndSwapObject ，如果成功break 失败自旋
   - 如果第一个节点hash值为MOVED，正在扩容，当前线程帮助扩容，helpTransfer(tab, f);
   - 对第一个节点加锁，并修改或插入 synchronized (f)
   - 如果 节点数 >= 8 变为红黑树
3. 扩容：
   - table 大小 * 2
   - 从后往前遍历，对有元素的节点加锁转换。
   - 转换完后把第一个节点变为 ForwardingNode，表示本节点扩容完成。
4. 定义
   - 直接使用transient volatile HashEntry<K,V>[] table保存数据，用table元素作为锁，实现对每一行数据加锁，减少冲突概率
   - 将数组加链表  -> 数组 + 链表 + 红黑树
5. 初始化
   - table为空进行初始化
   - 如果sizectl < 0 有线程在初始化，yield 让出CPU
   - 初始化的时候让 sizectl = -1;
6. size
   - 通过volatile变量的basesize记录元素个数，添加，删除元素通过addCount方法更新 basecount
   - 通过累加baseCount和CounterCell数组中的数量，即可得到元素的总个数

### 1.7 
1. 定义
   - 每一个segment都是一个hashEntry<>[] table，每一个元素都是hashEntry的单向队列，减少并发冲突，不属于同一个segment节点并发操作
   - segment 继承ReentrantLock可作为互斥锁使用
2. put
   - put的时候 通过hash找到segments 数组中的 segment，如果为 null，cas初始化，在加锁执行segment的put操作。
3. size
   - 连续计算元素个数，最多3次，如果连续两次不同，给每个segment加锁，在计算一次

