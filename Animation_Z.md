```cpp
struct Animation_Z : ResourceObject_Z
{
    float a;
    float b;
    std::uint16_t c;
    std::uint16_t d;
    PascalArray<Vec3f> vectors;
    std::uint32_t unknown0Count;
    struct Unknown0
    {
        std::uint8_t data[10][4];
    } unknown0s[unknown0Count];
    std::uint16_t unknown2flag;
    std::uint32_t unknown2Count;
    struct Unknown2
    {
       struct Unknown
       {
           std::uint32_t unknown0;
           std::uint32_t unknown1;
       } unknowns[3];
    } unknown2s[unknown2Count];
    std::uint16_t unknown3flag;
    PascalArray<Unknown2> unknown3s;
    std::uint32_t unknown4Count;
    struct Unknown4
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1Count;
        struct Unknown1
        {
           std::uint32_t unknown0;
           std::uint32_t unknown1;
           std::uint32_t unknown2;
           std::uint32_t unknown3;
           std::uint32_t unknown4;
        } unknown1s[unknown1Count];
    } unknown4s[unknown4Count];
    std::uint16_t unknown5flag;
    std::uint32_t unknown5Count;
    struct Unknown5
    {
       std::uint32_t unknown0;
       std::uint32_t unknown1;
       std::uint32_t unknown2;
    } unknown5s[unknown5Count];
    std::uint16_t unknown6flag;
    PascalArray<Unknown5> unknown6s;
    std::uint16_t unknown7flag;
    PascalArray<Unknown2> unknown7s;
    std::uint16_t unknown8flag;
    PascalArray<Unknown2> unknown8s;
    std::uint16_t unknown9flag;
    PascalArray<Unknown5> unknown9s;
    std::uint16_t unknown10flag;
    PascalArray<Unknown5> unknown10s;
    std::uint16_t unknown11flag;
    PascalArray<Unknown5> unknown11s;
    std::uint32_t unknown12Count;
    struct Unknown12
    {
       std::uint32_t unknown0;
       std::uint32_t unknown1;
       std::uint32_t unknown2;
       std::uint32_t unknown3;
       std::uint32_t unknown4;
       std::uint32_t unknown5;
       std::uint32_t unknown6;
    } unknown12s[unknown12Count];
    std::uint32_t unknown13Count;
    struct Unknown13
    {
       std::uint32_t unknown0;
       std::uint32_t unknown1;
       std::uint32_t unknown2;
       std::uint32_t unknown3;
       std::uint32_t unknown4;
       std::uint32_t unknown5;
       std::uint32_t unknown6;
    } unknown13s[unknown13Count];
    std::uint32_t unknown14Count;
    struct Unknown14
    {
       std::uint32_t unknown0;
       std::uint32_t unknown1;
       std::uint32_t unknown2;
    } unknown14s[unknown14Count];
    std::uint32_t unknown15Count;
    struct Unknown15
    {
       std::uint32_t unknown0;
       std::uint32_t unknown1;
       std::uint32_t unknown2;
    } unknown14s[unknown15Count];
};
```
