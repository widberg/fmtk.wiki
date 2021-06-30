```cpp
struct Particles_Z : Object_Z
{
    std::uint32_t unknown0Count;
    struct Unknown0
    {
         std::uint32_t data[19];
         std::uint16_t unknown1flag;
         std::uint32_t unknown1Count;
         struct Unknown1
         {
             std::uint32_t unknown0;
             std::uint32_t unknown1;
             std::uint32_t unknown2;
         } unknown1s[unknown1Count];
         std::uint16_t unknown2flag;
         std::uint32_t unknown2Count;
         struct Unknown2
         {
             std::uint32_t unknown0;
             std::uint32_t unknown1;
             std::uint32_t unknown2;
             std::uint32_t unknown3;
             std::uint32_t unknown4;
         } unknown2s[unknown2Count];
         std::uint16_t unknown3flag;
         PascalArray<Unknown2> unknown3s;
         std::uint16_t unknown4flag;
         std::uint32_t unknown4Count;
         struct Unknown4
         {
             std::uint32_t unknown0;
             std::uint32_t unknown1;
         } unknown4s[unknown4Count];
         std::uint16_t unknown5flag;
         std::uint32_t unknown5Count;
         struct Unknown5
         {
             std::uint32_t unknown0;
             std::uint32_t unknown1;
             std::uint32_t unknown2;
             std::uint32_t unknown3;
         } unknown5s[unknown5Count];
         std::uint16_t unknown6flag;
         PascalArray<Unknown5> unknown6s;
         std::uint16_t unknown7flag;
         PascalArray<Unknown4> unknown7s;
         std::uint32_t unknown8;
    } unknown0s[unknown0Count];
    std::uint32_t unknown1Count;
    struct Unknown1
    {
        std::uint8_t data[64];
    } unknown1s[unknown1Count];
    std::uint32_t unknown2;
    std::uint16_t unknown3;
};
```

```cpp
struct ParticlesData_Z : ResourceObject_Z
{
    std::uint32_t equals257;
        // Always 257
    float positionX;
    float positionY;
    float positionZ;
    float velocityX;
    float velocityY;
    float velocityZ;
    std::uint32_t shortsCount;
    std::uint16_t shorts[shortsCount];
    std::uint32_t zero;
        // Always 0
};
```
