Network Entity IDs follow the format of:
- 32 bits total, a requirement from the Minecraft protocol.
- First 8 bits represent the ID of the World Server the entity belongs to.
- Last 24 bits represent a counter from 0 to 16777216, incremented every time an entity is created in the World Server.

#### Reclamation

When an entity is removed/despawned, it will release it's network entity ID back to the World Server.
World Servers prefer to use available reclaimed IDs where possible, and using the counter otherwise.