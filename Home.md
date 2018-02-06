# 分布式架构

## 1 分布式Java应用
### 1.1 基于Java自身技术实现消息方式的系统间通信
    基于Java自身包实现消息方式的系统通信方式有
    1）TCP/IP+BIP
    2）TCP/IP+NIP
    3）UDP/IP+BIO
    4）UDP/IP+NIO 

#### 1）TCP/IP+BIO
    在Java中可基于Socket、ServerSocket来实现TCP/IP+BIO的系统间通信。
    Socket主要用于实现建立连接及网络IO的操作，
    ServerSocket主要用于实现服务器端端口的监听及Socket对象的获取。

**Client端**
    
    import java.io.BufferedReader;
    import java.io.IOException;
    import java.io.InputStreamReader;
    import java.io.PrintWriter;
    import java.io.UnsupportedEncodingException;
    import java.net.InetSocketAddress;
    import java.net.Socket;
    import java.net.SocketAddress;
    import java.net.SocketException;

    public class Client {
	public static void main(String[] args){
            Socket socket = null;
	    // 目标IP地址
            String host = "127.0.0.1";
            // 目标端口
            int port = 9527;
	    try {
		// 创建链接，如果域名解析不了会抛出UnknowHostException，当连接不上时会抛出
		// IOException
		// 如果希望控制建立连接的超时时间，可以先调用new Socket()，然后调用
		// socket.connect(SocketAddress类型的目标地址，以毫秒为单位的超时时间)
		socket = new Socket();
		// 创建SocketAddress对象
		SocketAddress address = new InetSocketAddress(host, port);
		socket.connect(address, 3000);
		// 设置读取服务端信息超时时间
		socket.setSoTimeout(3000);
		// 创建读取服务器返回流的BufferReader
		BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream(),"UTF-8"));
	        // 创建向服务器写入流的PrintWriter
		PrintWriter out = new PrintWriter(socket.getOutputStream(),true);
		// 向服务器发送字符串信息，要注意，此处如果写失败也不会抛出异常信息，并且一直会阻塞到写入
		// 操作系统或网络IO出现异常为止
		out.println("hello");
		// 阻塞读取服务端的返回信息，以下代码会阻塞到服务端返回信息，或网络IO出现异常为止，如果希望
		// 在超过一段时间后就不阻塞了，那么要在创建Socket对象后调用socket.setSoTimout(毫秒为单位的超时时间)
		String result = in.readLine();
		System.out.println("服务端返回的参数为："+result);
		out.close();
		in.close();
	     } catch (SocketException e) {
		e.printStackTrace();
	     } catch (UnsupportedEncodingException e) {
		e.printStackTrace();
	     } catch (IOException e) {
		e.printStackTrace();
	     } finally {
		if(socket != null){
		    try {
			socket.close();
		    } catch (IOException e) {
			socket = null;
			System.out.println("客户端 finally 异常:" + e.getMessage());
		    }
	        }
             }
        }
    }

**Server端**

    import java.io.BufferedReader;
    import java.io.IOException;
    import java.io.InputStreamReader;
    import java.io.PrintWriter;
    import java.net.ServerSocket;
    import java.net.Socket;

    public class Server {
	    public static void main(String[] args){
		ServerSocket serverSocket = null;
		Socket socket = null;
		try {
			// 创建本地指定端口的监听，如端口冲突则抛出SocketException，
			// 其他网络IO方面的异常则抛出IOException
			serverSocket = new ServerSocket(9527);
			// 接受客户端建立连接的请求，并返回Socket对象，以便和客户端进行交互，交互的方式和客户端相同，
			// 也是通过Socket.getInputStream和Socket.getOutputStream来进行读写操作，此方法会一直阻
			// 塞到有客户端发送建立连接的请求，如果希望此方法最多阻塞一定的时间，则要在创建ServerSocket后
			// 调用其setSoTimeout(以毫秒为单位的超时时间)
			socket = serverSocket.accept();
			BufferedReader input = new BufferedReader(new InputStreamReader(socket.getInputStream(), "UTF-8"));
			String clientInputStr = input.readLine();
			System.out.println("客户端发送："+clientInputStr);
			PrintWriter out = new PrintWriter(socket.getOutputStream());
			out.println("hello too");
			out.close();
			input.close();
		} catch (Exception e) {
			e.printStackTrace();
		} finally {
			if(socket != null){
				try {
					socket.close();
				} catch (IOException e) {
					socket = null;
					System.out.println("服务端 finally 异常:" + e.getMessage());
				}
			}
		}
	    }
    }

