```cpp
struct Particles_Z : Object_Z
{
    std::uint32_t elementCount;
    struct ParticlesElement
    {
         std::uint32_t data[19];
         std::uint16_t unknown1flag;
         std::uint32_t unknown1Count;
         struct KeyframerVec2fLinearComp
         {
             std::uint32_t unknown0;
             std::uint32_t unknown1;
             std::uint32_t unknown2;
         } unknown1s[unknown1Count];
         std::uint16_t unknown2flag;
         std::uint32_t unknown2Count;
         struct KeyframerVec4fLinearComp
         {
             std::uint32_t unknown0;
             std::uint32_t unknown1;
             std::uint32_t unknown2;
             std::uint32_t unknown3;
             std::uint32_t unknown4;
         } unknown2s[unknown2Count];
         std::uint16_t unknown3flag;
         PascalArray<KeyframerVec4fLinearComp> unknown3s;
         std::uint16_t unknown4flag;
         std::uint32_t unknown4Count;
         struct KeyframerFloatLinearComp
         {
             std::uint32_t unknown0;
             std::uint32_t unknown1;
         } unknown4s[unknown4Count];
         std::uint16_t unknown5flag;
         std::uint32_t unknown5Count;
         struct KeyframerVec3fLinear
         {
             std::uint32_t unknown0;
             std::uint32_t unknown1;
             std::uint32_t unknown2;
             std::uint32_t unknown3;
         } unknown5s[unknown5Count];
         std::uint16_t unknown6flag;
         PascalArray<KeyframerVec3fLinear> unknown6s;
         std::uint16_t unknown7flag;
         PascalArray<KeyframerFloatLinearComp> unknown7s;
         crc32_t unknownCRC32;
    } elements[elementCount];
    PascalArray<Mat4f> mats;
    std::uint32_t unknown2;
    std::uint16_t unknown3;
};
```

```cpp
//------------------------------------------------
//--- 010 Editor v11.0.1 Binary Template
//------------------------------------------------

struct Particles_Z
{
    uint32 unknown0Count;
    struct Unknown0
    {
         uint32 data[19];
         uint16 unknown1flag;
         uint32 unknown1Count;
         struct Unknown1
         {
             uint32 unknown0;
             uint32 unknown1;
             uint32 unknown2;
         } unknown1s[unknown1Count];
         uint16 unknown2flag;
         uint32 unknown2Count;
         struct Unknown2
         {
             uint32 unknown0;
             uint32 unknown1;
             uint32 unknown2;
             uint32 unknown3;
             uint32 unknown4;
         } unknown2s[unknown2Count];
         uint16 unknown3flag;
         uint32 unknown3Count;
         Unknown2 unknown3s[unknown3Count];
         uint16 unknown4flag;
         uint32 unknown4Count;
         struct Unknown4
         {
             uint32 unknown0;
             uint32 unknown1;
         } unknown4s[unknown4Count];
         uint16 unknown5flag;
         uint32 unknown5Count;
         struct Unknown5
         {
             uint32 unknown0;
             uint32 unknown1;
             uint32 unknown2;
             uint32 unknown3;
         } unknown5s[unknown5Count];
         uint16 unknown6flag;
         uint32 unknown6Count;
         Unknown5 unknown6s[unknown6Count];
         uint16 unknown7flag;
         uint32 unknown7Count;
         Unknown4 unknown7s[unknown7Count];
         uint32 unknown8;
    } unknown0s[unknown0Count];
    uint32 matCount;
    float mats[matCount * 16];
    uint32 unknown2;
    uint16 unknown3;
} particles;
```

```cpp
//------------------------------------------------
//--- 010 Editor v11.0.1 Binary Template
//------------------------------------------------

struct Particles_Z_Alt
{
    uint32 elementCount;
    struct ParticlesElement
    {
         byte unknown[76];
         uint16 unknown1flag;
         uint32 unknown1Count;
         struct Unknown1
         {
             uint32 unknown0;
             uint32 unknown1;
         } unknown1s[unknown1Count];
         uint16 unknown2flag;
         uint32 unknown2Count;
         struct Unknown2
         {
             uint32 unknown0;
             uint32 unknown1;
             uint32 unknown2;
         } unknown2s[unknown2Count];
         uint16 unknown3flag;
         uint32 unknown3Count;
         Unknown2 unknown3s[unknown3Count];
         uint16 unknown4flag;
         uint32 unknown4Count;
         struct Unknown4
         {
             uint32 unknown0;
             uint32 unknown1;
         } unknown4s[unknown4Count];
         uint16 unknown5flag;
         uint32 unknown5Count;
         struct Unknown5
         {
             uint32 unknown0;
             uint32 unknown1;
             uint32 unknown2;
             uint32 unknown3;
         } unknown5s[unknown5Count];
         uint16 unknown6flag;
         uint32 unknown6Count;
         Unknown5 unknown6s[unknown6Count];
         uint16 unknown7flag;
         uint32 unknown7Count;
         Unknown4 unknown7s[unknown7Count];
         uint32 unknown8;
    } elements[elementCount];
    uint32 matCount;
    float mats[matCount * 16];
    uint32 unknown2;
    uint16 unknown3;
} particles;
```

# ParticlesData_Z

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