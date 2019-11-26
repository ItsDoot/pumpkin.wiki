Pumpkin is split into 3 primary components (as Vert.x Verticles):

- Network Server
- World Server
- Chat Server

# Network Server

What a network server handles:
- Receiving packets from client sockets and sending them off to world servers as events
- Receiving events from world servers and sending them off to client sockets as packets

The goal for network servers is to be completely version independent, by translating events from world servers to their respective type of packet of their client version.

# World Server

All that World Servers require of a client is for them to meet the minimum version requirement set by the World Server, letting the Network Servers handle the translation. This in theory would allow a 1.14.4 client to connect to a Classic server, for example.

What a world server handles:
- Entities
- Chunks
- Blocks
- Items
- Inventories

Possible ideas for Worker Verticles:
- Off-load World Gen
- Off-load Path Finding / AI

# Chat Server

What a chat server handles:
- Processing received chat packets
- Sending out processed chat packets

## EventBus Specification
- `chat:<chat-server-id>:connect`
  - Message Type: `SocketAddress` - The client wanting to connect.
  - Connect to the given chat server.
- `chat:<chat-server-id>:disconnect`
  - Message Type: `SocketAddress` - The client wanting to disconnect.
  - Disconnect from the given chat server.