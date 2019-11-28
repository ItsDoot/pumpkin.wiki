The primary function of Network Servers is the translation of packets into events, and vice versa.

## Translator
```kotlin
interface EventTranslator<E : Event, P : Packet> {
    fun toPacket(version: ProtocolVersion, event: E): P

    fun fromPacket(version: ProtocolVersion, packet: P): E
}
```