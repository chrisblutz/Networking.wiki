The `Server` class contains four different constructors that allow for several optional parameters.

####*Port* and *Name* Constructor:####

This is the most basic constructor in the `Server` class.  It allows a developer to set the port a server will open on and the name of the server.

```java
Server server = new Server(12345, "Example);
```

####*Port*, *Name*, and *Maximum Connections* Constructor:####

This constructor allows a developer to set the maximum number of concurrent connections allowed to a server at any one time.  If another connection is attempted, it will be rejected.

```java
Server server = new Server(12345, "Example", 20);
```

####*Port*, *Name*, and *Failed Client Check Rate* Constructor:####

This constructor allows a developer to set an interval in milliseconds at which the server will check for failed/disconnected clients.  When one is detected, it will be removed and its respective method will be called in any `ServerListeners` attached to the server.

```java
Server server = new Server(12345, "Example", 5000);
```

####*Port*, *Name*, *Maximum Connections*, and *Failed Client Check Rate* Constructor:####

This constructor allows a developer to set both the maximum number of connections allowed and an interval at which to check for failed clients.

```java
Server server = new Server(12345, "Example", 20, 5000);
```