Pumpkin is split into 3 primary components:

- Network Server
- World Server
- Chat Server

# Network Server

What a network server handles:
- Receiving packets from client sockets
- Sending out packets to client sockets

# World Server

What a world server handles:
- Entities
- Chunks
- Blocks
- Items
- Inventories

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