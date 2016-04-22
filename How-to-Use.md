###Setting up the Server###
To set up an SNL `Server` object, all you need is the server's name (for identification) and the port you want to open the server on.
First, create the `Server` object by calling one of its constructors.  Here, we will use the most basic constructor that just takes a port and a name.
```java
Server server = new Server(12345, "Test Server");
```
Next, add a `ServerListener`.  Server listeners allow programs to receive packets and respond to them.
```java
server.addNetworkListener(new ServerListener() {
    // See below for methods
});
```
The `ServerListener` interface contains four different methods that need to be overridden.  These are `onConnect()`, `onReceive()`, `onTimeout()`, and `onClientFailure()`.  

 - **`onConnect()`**: This method takes a `Connection` and a `Packet` as parameters, and is called when a client first connects to a server.  The packet passed to this method will be the first packet sent to the client by this server and the first thing the client will see after connecting.
 - **`onReceive()`**: This method takes a `Connection` and a `Packet` as parameters, and is called whenever the server receives a packet from the client.  The packet passed to this method is the packet received from the client.
 - **`onTimeout()`**: This method takes a `Connection` as a parameter, and is called whenever a connection times out.  The connection passed to this method represents the connection that encountered the error.
 - **`onClientFailure()`**: This method takes a `Connection` as a parameter, and is called whenever a client stops responding (i.e. the client encountered an error, closed, etc.).  The connection passed to this method represents the connection to the client that encountered the error.
