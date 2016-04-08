**This page needs to be updated to fit current development!**

LSNL provides two basic classes that you will need: `Server` and `Client`.
#### The Server: ####
In your server-side code, create a server object.  The `Server` constructor we will use in this example requires two parameters: the server name and the port on which to listen for connections.  For details on the all of the `Server` constructors, see [here](https://github.com/LutzBlox/Networking/wiki/Server-Constructors).  For this example, we will call the server _BasicExampleServer_ and open it on port _12345_:

```java
Server server = new Server(12345, "BasicExampleServer");
```

The client and server will communicate with `Packets`.  A packet is basically a map of data that is sent over a `Connection`.  To receive packets or reply to them, we need to add a `ServerListener`:

```java
server.addNetworkListener(new ServerListener() {

    @Override
    public void onReceive(Connection connection, Packet packet) {
         
    }

    @Override
    public Packet onConnect(Connection connection, Packet data) {
         
        return data;
    }

    @Override
    public void onTimeout(Connection connection) {
         
    }

    @Override
    public void onClientFailure(Connection connection) {
         
    }
});
```

There are two methods you should know in the `ServerListener`: `onConnect()` and `onReceive()`.  `onConnect()` will be called when a client connects.  This packet returned from this method is the packet that will be sent to the client first.  The packet passed to this packet contains all default server data.  For this tutorial, we will not edit this method.  The `onReceive()` method is called when the server receives a packet from a client `Connection`.  To reply to to the packet, we will call `sendPacket()` on the `Connection` object passed to the `onReceive()` method.  The `sendPacket()` method takes two parameters: the packet to send, and a `boolean` that tells the `Connection` whether or not to expect a response.  If you expect to be constantly sending back and forth, you should set this to `true`, because this allows timeouts to be triggered.  However, if you expect there will be breaks between packets, set this to `false` or you may trigger false timeouts.  For the purpose of this tutorial, we will assume that the client and server will be in constant communication:

```java
public void onReceive(Connection connection, Packet packet) {
    
    // Read data from the received packet here

    Packet p = new Packet();
    // Add data to the packet here

    connection.sendPacket(p, true);
}
```

Finally, to start the server and begin accepting client connections, call `start()`:

```java
server.start();
```

_See <a href="https://github.com/LutzBlox/Networking/wiki/Creating-a-Basic-Connection-%28Finalized-Server-Code%29" target="_blank">here</a> for the finalized server-side code._

#### The Client ####

In your client-side code, create a client object and pass it the IP address to connect to, the port to use on that IP, and a name for the client.  For this example we will assume that both sides are running on the same computer, so we will use _localhost_ as the IP, and the server opened on port _12345_, so we'll use that here as well:

```java
Client client = new Client("localhost", 12345);
```

Next, we need to add a `ClientListener` to listen for packets sent from the server:

```java
client.addNetworkListener(new ClientListener() {

    @Override
    public void onReceive(Connection connection, Packet packet) {
        
    }

    @Override
    public void onConnect(Packet packet) {
        
    }

    @Override
    public void onTimeout(Connection connection) {
        
    }
});
```

For this example we will need two methods: `onConnect()` and `onReceive()`.  `onConnect()` is called when the first packet is received from the server (this is the same packet passed through the server's `onConnect()` method).  The `onReceive()` method is called for every packet received after the first.  Just like in the server, we will reply to a packet with another empty packet:

```java
@Override
public void onReceive(Connection connection, Packet packet) {
    
    // Read data from the received packet here

    Packet p = new Packet();
    // Add data to the packet here

    connection.sendPacket(p, true);
}

@Override
public void onConnect(Packet packet) {
    
    // Read data from the first received packet here

    Packet p = new Packet();
    // Add data to the packet here

    connection.sendPacket(p, true);
}
```

Finally, to start the client and attempt a connection, call `connect()`:

```java
client.connect();
```

_See <a href="https://github.com/LutzBlox/Networking/wiki/Creating-a-Basic-Connection-%28Finalized-Client-Code%29" target="_blank">here</a> for the finalized client-side code._