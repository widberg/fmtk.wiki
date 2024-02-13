[XLive](XLive) is used for matchmaking and facilitating peer-to-peer communication. Since the online functionality is peer-to-peer, the "server" is included in the game binary. FUEL uses ports `1000` over UDP. In the future, this page will contain protocol information and a [Wireshark dissector](https://wiki.wireshark.org/Lua/Dissectors).

Ports used by [XLiveLessNess](XLive#xlivelessness)

```cpp
uint16_t xlive_base_port = 0;
uint16_t xlive_base_port_broadcast_spacing_start = 2000;
uint16_t xlive_base_port_broadcast_spacing_increment = 100;
uint16_t xlive_base_port_broadcast_spacing_end = 2400;
HANDLE xlive_base_port_mutex = 0;
uint16_t xlive_port_online = 3074;
uint16_t xlive_port_system_link = 0;
```