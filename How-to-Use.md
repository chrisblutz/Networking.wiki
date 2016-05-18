###Contents###
 - [Setting up the Server](#setting-up-the-server)
   - [Branching Listeners](#branching-listeners)
 - [Setting up the Client](#setting-up-the-client)
 - [Sending Data](#sending-data)
 - [Using Error Reporters](#using-error-reporters)

-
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

After adding these methods, the server listener should look something like this:
```java
server.addNetworkListener(new ServerListener() {
    
    @Override
    public Packet onConnect(Connection c, Packet p){
        
        return p;
    }
    
    @Override
    public void onReceive(Connection c, Packet p){
        
    }
    
    @Override
    public void onTimeout(Connection c){
        
    }
    
    @Override
    public void onClientFailure(Connection c){
        
    }
});
```
To start the server, call the `start()` method.  This will open the server's listener thread so it begins to listen for incoming connections.
```java
server.start();
```

####Branching Listeners####
SNL provides a way to branch listeners for certain connections.  Branching listeners allows programs to split different kinds of connections into different listeners, reducing the need for multiple `if` statements inside one listener to simply determine the type of each connection.  For instance, if one connection was being used to update data on the server, while another was being used to retrieve data for a client program, these two connections could be branched off into two different `ServerListener` objects.

The `BranchRegistry` class contains all of the methods needed to deal with branching.  To create a branch, a branch ID and a `BranchingServerListener` are needed.
```java
BranchRegistry.registerBranchId("test-branch", new BranchingServerListener(){
    // See below for methods
});
```
The `BranchingServerListener` class only requires three methods to be implemented: `onReceive()`, `onTimeout()`, and `onClientFailure()`.  These methods operate identically to their counterparts in the default `ServerListener` interface.  The branching listener does not provide an `onConnect()` method, however, because the original server listener would have sent the client the first packet.  The branch does not happen until the server receives the first packet from the client (although the branch command can be sent at any point after the first packet and branching will still occur).
The final `BranchRegistry` call should look something like this:
```java
BranchRegistry.registerBranchId("test-branch", new BranchingServerListener(){    
    
    @Override
    public void onReceive(Connection c, Packet p){
        
    }
    
    @Override
    public void onTimeout(Connection c){
        
    }
    
    @Override
    public void onClientFailure(Connection c){
        
    }
});
```

To tell it to branch a client, the server needs to receive a packet telling it which branch to add the connection to.  The `Client` class contains a method to do this.  All it needs is the branch ID and a packet to add the data to.
```java
Packet packet = new Packet();
// Add other data
Client.addBranchCommandPacketData(packet, "test-branch");
```
When the server receives the packet created above, it will automatically find the `test-branch` branching listener and set the connection to that listener instead of the default server listener.

-
###Setting up the Client###
To set up the `Client` object, all you need is the IP to connect to, the port to connect on, and the name of the client (for identification).
```java
Client client = new Client("0.0.0.0", 12345, "Test Client");
```
Next, add a `ClientListener`.  Client listeners allow programs to receive packets and respond to them.
```java
client.addNetworkListener(new ClientListener() {
    // See below for methods
});
```
The `ClientListener` interface has three methods that need to be implemented: `onConnect()`, `onReceive()`, and `onTimeout()`.

 - **`onConnect()`**: This method takes a `Packet` as a parameter, and is called when the client receives its first packet  from the server.  The packet passed to this method is the packet received.
 - **`onReceive()`**: This method takes a `Connection` and a `Packet` as parameters, and is called when the client receives packets from the server (excluding the first one, which triggers `onConnect()`).  The packet passed to this method is the packet received from the server.
 - **`onTimeout()`**: This method takes a `Connection` as a parameter, and is called when the client's connection to the server times out.  The connection passed to this method represents the client's connection to the server.

After adding these methods, the client listener should look something like this:
```java
client.addNetworkListener(new ClientListener() {
    
    @Override
    public void onConnect(Packet p){
        
    }
    
    @Override
    public void onReceive(Connection c, Packet p){
        
    }
    
    @Override
    public void onTimeout(Connection c){
        
    }
});
```
To connect the client to the server at the specified IP on the specified port, call the `connect()` method.
```java
client.connect();
```

-
###Sending Data###
The `Connection` class provides the `sendPacket()` method to allow developers to send data.  However, the `Client` and `Server`

-
###Using Error Reporters###
Occasionally, clients or servers will throw errors, and SNL provides the `ErrorReporter` class to allow these to be outputted.  To add an error reporter to a client or a server, call the `addErrorReporter()`:
```java
client.addErrorReporter(reporter);
```
There are a few kinds of reporters that allow errors to be outputted to different locations, including files, `PrintStreams`, or other output streams.

 - **Standard `System.err` Reporter**: This reporter allows output to be printed to the standard `System.err` stream.  It can be obtained by calling `ErrorReporterFactory.newInstance()`.
 - **`StreamErrorReporter`**: This error reporter allows output to be printed to an `OutputStream`.  The easiest way to obtain an instance is to call `ErrorReporterFactory.newInstance(outputStream)`.
 - **`PrintStreamErrorReporter`**: This error reporter allows output to be printed to a `PrintStream`.  The easiest way to obtain an instance is to call `ErrorReporterFactory.newInstance(printStream)`.
 - **`FileErrorReporter`**: This error reporter allows output to be printed to a file.  The easiest way to obtain an instance is to call `ErrorReporterFactory.newInstance(file)`.

-