[Chum World PARTICLES](https://github.com/Jellonator/chum-world/wiki/PARTICLES)  
[ImFUEL Particles_Z](https://github.com/widberg/ImFUEL/blob/master/patterns/Particles_Z.hexpat)

```cpp
struct Particles_Z : Object_Z {
    PascalArray<struct ParticlesEmitter_Z {
         std::uint16_t unknown00;
         std::uint16_t unknown01;
         float unknown1;
         float unknown2;
         float unknown3;
         float unknown4;
         float unknown5;
         float unknown6;
         float unknown7;
         float unknown8;
         float unknown9;
         float unknown10;
         float unknown11;
         float unknown12;
         float unknown13;
         float unknown14;
         float unknown15;
         float unknown16;
         float unknown17;
         std::uint32 flags;
         KeyframerVec2fLinear_Z unknown60;
         KeyframerVec4fLinear_Z unknown61;
         KeyframerVec4fLinear_Z unknown62;
         KeyframerFloatLinear_Z unknown63;
         KeyframerVec3fLinear_Z unknown64;
         KeyframerVec3fLinear_Z unknown65;
         KeyframerFloatLinear_Z unknown66;
         crc32_t materialAnimCRC32;
    }> particlesEmitters;
    PascalArray<Mat4f> mats;
    float unknown2;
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
         uint16 unknown00;
         uint16 unknown01;
         float unknown1;
         float unknown2;
         float unknown3;
         float unknown4;
         float unknown5;
         float unknown6;
         float unknown7;
         float unknown8;
         float unknown9;
         float unknown10;
         float unknown11;
         float unknown12;
         float unknown13;
         float unknown14;
         float unknown15;
         float unknown16;
         float unknown17;
         uint32 unknownFlags;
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
         uint32 materialAnimCRC32;
    } unknown0s[unknown0Count] <optimize=false>;
    uint32 matCount;
    float mats[matCount * 16];
    float unknown2;
    uint16 unknown3;
} particles;
```

# ParticlesData_Z

[ImFUEL ParticlesData_Z](https://github.com/widberg/ImFUEL/blob/master/patterns/ParticlesData_Z.hexpat)

```cpp
struct ParticlesData_Z : ResourceObject_Z {
    std::uint32_t equals257;
        // Always 257
    float positionX;
    float positionY;
    float positionZ;
    float velocityX;
    float velocityY;
    float velocityZ;
    PascalArray<std::uint16_t> shorts;
    std::uint32_t zero;
        // Always 0
};
```