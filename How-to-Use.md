###Contents###
 - [Setting up the Server](#setting-up-the-server)
   - [Branching Listeners](#branching-listeners)
 - [Setting up the Client](#setting-up-the-client)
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