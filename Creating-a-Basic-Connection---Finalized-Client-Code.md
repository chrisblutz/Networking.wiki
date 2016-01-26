```java
Client client = new Client("localhost", 12345);
client.addNetworkListener(new ClientListener() {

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

    @Override
    public void onTimeout(Connection connection) {

    }
});
client.connect();
```