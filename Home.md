# 分布式架构

## 1 分布式Java应用
### 1.1 基于Java自身技术实现消息方式的系统间通信
    基于Java自身包实现消息方式的系统通信方式有
    1）TCP/IP+BIP
    2）TCP/IP+NIP
    3）UDP/IP+BIO
    4）UDP/IP+NIO 

#### 1）TCP/IP+BIO
    在Java中可基于Socket、ServerSocket来实现TCP/IP+BIO的系统间通信。Socket主要用于实现建立连接及网络IO的操作，ServerSocket主要用
于实现服务器端端口的监听及Socket对象的获取。

**Client端**
    
    sadf

