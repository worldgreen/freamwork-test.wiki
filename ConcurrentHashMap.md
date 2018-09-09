1. sizeCtl 含义
   - -1表示table正在初始化
   - -n表示有 n - 1个线程在扩容
   - 为正
      - 如果table没有初始化，表示表需要初始化的大小
      - 如果初始化完成，表示table容量，通常为table大小 * 0.75
2. put 函数
   - 如果table 为空，初始化table tab = initTable();
   - 如果对应位置为空，cas加入到空节点地方，不容加锁
   - 如果第一个节点hash值为MOVED，正在扩容，当前线程帮助扩容
   - 对第一个节点加锁，并修改或插入 synchronized (f)
   - 如果 节点数 >= 8 变为红黑树
3. 扩容：
   - table 大小 * 2