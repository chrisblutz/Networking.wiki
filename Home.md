# ![SNL Logo](https://raw.githubusercontent.com/chrisblutz/Networking/master/images/logo-tilted.png) Simplified Networking Library #
### What is the Simplified Networking Library (SNL)? ###
The Simplified Networking Library aims to make sending data between servers and clients much easier than in basic Java.  It allows developers to focus more on the backbone of their program, rather than the networking code.
For instance, it can convert entire loops of `Socket` calls to a few easy-to-use lines of code:
```java
Server server = new Server(12345, "Test Server");
server.addNetworkListener(new ServerListener(){
   // ...
}
server.start();
```
Data packets in SNL are stored as `Packet` objects, which are easy to manipulate, and data can be sent across a connection by using one method call.
```java
Packet p = new Packet();
// ...
server.sendPacket(p, false);
```
SNL uses a multi-threaded approach, so latency or connection failures will not cause programs to hang.  It also allows developers to respond to different errors such as network timeouts easily.

SNL provides special client and server objects that offer further functionality, such as the `RelayClient` and `RelayServer`, which allow packets to be sent from one client to another by relaying them through a central server.


For a guide on installation and setup, see [How to Install](https://github.com/chrisblutz/Networking/wiki/How-to-Install).  
For instructions or tutorials, see [How to Use](https://github.com/chrisblutz/Networking/wiki/How-to-Use).