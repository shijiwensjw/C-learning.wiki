## 一些成员函数
1. join方法是一个阻塞调用：它可以暂停当前线程，直到调用join的线程运行结束
  （有时可用来控制线程乱序，通过阻塞使多个线程一个一个执行）
2. sleep()可以在预计的一段时间或一个特定的时间点后才让线程继续执行

## 编译方法
   `g++ thread_01.cpp -o thread_01 -lboost_thread -lboost_system`