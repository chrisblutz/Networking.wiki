```java
Server server = new Server(12345, "BasicExample");
server.addNetworkListener(new ServerListener() {

    @Override
    public void onReceive(Connection connection, Packet packet) {

        // Read data from the received packet here

        Packet p = new Packet();
        // Add data to the packet here

        connection.sendPacket(p, true);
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
server.start();
```