```cpp
struct GwRoad_Z : ResourceObject_Z
{
    // thiscall 007DAAF0
    // thiscall 008145A0
    // thiscall 006CFEA0
    // end thiscall
    std::uint32_t unknown0Count;
    std::uint32_t unknown1;
    std::uint32_t unknown2;
    std::uint32_t unknown3;
    std::uint32_t unknown4;
    struct Unknown0
    {
        std::uint8_t flag;
            // 0x80 seams to do something
        std::uint32_t unknown0Count;
        struct Unknown0
        {
            std::uint8_t unknown0;
            std::uint8_t unknown1;
            std::uint8_t unknown2;
            std::uint8_t unknown3;
            std::uint8_t unknown4;
        } unknown0s[unknown0Count];
    } unknown0s[unknown0Count];
    std::uint32_t unknown5Count;
    std::uint32_t unknown6;
    std::uint32_t unknown7;
    std::uint32_t unknown8;
    std::uint32_t unknown9;
    struct Unknown5
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1;
        std::uint32_t unknown2;
        std::uint32_t unknown3;
        std::uint32_t unknown4;
        std::uint32_t unknown5;
        std::uint32_t unknown6;
        std::uint32_t unknown7;
        std::uint32_t unknown8s[unknown0 & 0xFFFF];
    } unknown5s[unknown5Count];
    std::uint32_t unknown10;
};
```
