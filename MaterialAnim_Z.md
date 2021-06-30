[Chum World MATERIALANIM](https://github.com/Jellonator/chum-world/wiki/MATERIALANIM)

```cpp
struct MaterialAnim_Z : ResourceObject_Z
{
    std::uint32_t unknown0Count;
    struct MaterialAnimZUnknown0
    {
        float unknown0;
        float unknown1;
    } unknown0s[unknown0Count];
    std::uint16_t unknown2flag;
    std::uint32_t unknown2Count;
    struct MaterialAnimZUnknown23
    {
        float unknown0;
        float unknown1;
        float unknown2;
    } unknown2s[unknown2Count];
    std::uint16_t unknown3flag;
    std::uint32_t unknown3Count;
    MaterialAnimZUnknown23 unknown3s[unknown3Count];
    std::uint16_t colors4flag;
    std::uint32_t colors4Count;
    struct Color
    {
        float unknown0;
        std::uin32_t rgba;
    } colors4s[colors4Count];
    std::uint16_t unknown5flag;
    std::uint32_t unknown5Count;
    struct MaterialAnimZUnknown56
    {
        float unknown0;
        float unknown1;
        float unknown2;
        float unknown3;
    } unknown5s[unknown5Count];
    std::uint16_t unknown6flag;
    std::uint32_t unknown6Count;
    MaterialAnimZUnknown56 unknown6s[unknown6Count];
    std::uint16_t colors7flag;
    std::uint32_t colors7Count;
    Color colors7s[colors7Count];
    std::uint16_t unknown8flag;
    std::uint32_t unknown8Count;
    struct MaterialAnimZUnknown89
    {
        float unknown0;
        float unknown1;
        float unknown2;
        float unknown3;
        float unknown4;
    } unknown8s[unknown8Count];
    std::uint16_t unknown9flag;
    std::uint32_t unknown9Count;
    MaterialAnimZUnknown89 unknown9s[unknown9Count];
    std::uint16_t unknown10flag;
    std::uint32_t unknown10Count;
    struct MaterialAnimZUnknown1011
    {
        float unknown0;
        float unknown1;
        float unknown2;
        float unknown3;
        float unknown4;
    } unknown10s[unknown10Count];
    std::uint16_t unknown11flag;
    std::uint32_t unknown11Count;
    MaterialAnimZUnknown1011 unknown11s[unknown11Count];
    std::uint32_t materialCRC32;
    float unknown_float;
    std::uint8_t unknown15;
};
```
