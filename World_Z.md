[Chum World WORLD](https://github.com/Jellonator/chum-world/wiki/WORLD)

```cpp
struct World_Z : ResourceObject_Z
{
    // thiscall 007AAD40
    std::uint32_t nodeCRC32;
    std::uint32_t warpCRC32;
    std::uint32_t gameObjCRC32;
    std::uint32_t unknown14;
    std::uint32_t genWorldCRC32;
    std::uint32_t nodeCRC32;
    PascalArray<std::uint32_t> unknown17s;
    PascalArray<std::uint8_t> unknowns;
    // thiscall 00643740
    Mat4f unknown0;
    PascalArray<std::int32_t> indices;
        // can be -1
    std::uint32_t unknow2Count;
    struct Unknown2
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1;
        std::uint32_t unknown2;
        std::uint32_t unknown3;
        std::uint32_t unknown4;
        std::uint32_t unknown5;
    } unknown2s[unknow2Count];
    // thiscall 00643740
    Mat4f unknown3s;
    PascalArray<std::uint32_t> unknown4s;
    PascalArray<Unknown2> unknown5s;
    // end thiscalls
    PascalArray<std::uint32_t> unknown6s;
    PascalArray<std::uint32_t> unknown7s;
    PascalArray<std::uint32_t> unknown8s;
    PascalArray<std::uint32_t> unknown9s;
    PascalArray<std::uint32_t> unknown10s;
    PascalArray<std::uint32_t> splineGraphCRC32s;
    PascalArray<std::uint32_t> unknown12s;
    PascalArray<std::uint32_t> unknown13s;
};
```

```cpp
//------------------------------------------------
//--- 010 Editor v11.0.1 Binary Template
//------------------------------------------------

struct World_Z
{
    uint32 unknown11;
    uint32 unknown12;
    uint32 unknown13;
    uint32 unknown14;
    uint32 unknown15;
    uint32 unknown16;
    uint32 unknown17count;
    uint32 unknown17s[unknown17count];
    uint32 unknownCount;
    byte unknowns[unknownCount];
    float unknown0[16];
    uint32 unknown1Count;
    uint32 unknown1s[unknown1Count];
    uint32 unknow2Count;
    struct Unknown2
    {
        uint32 unknown0;
        uint32 unknown1;
        uint32 unknown2;
        uint32 unknown3;
        uint32 unknown4;
        uint32 unknown5;
    } unknown2s[unknow2Count];
    float unknown3s[16];
    uint32 unknown4Count;
    uint32 unknown4s[unknown4Count];
    uint32 unknown5Count;
    Unknown2 unknown5s[unknown5Count];
    uint32 unknown6Count;
    uint32 unknown6s[unknown6Count];
    uint32 unknown7Count;
    uint32 unknown7s[unknown7Count];
    uint32 unknown8Count;
    uint32 unknown8s[unknown8Count];
    uint32 unknown9Count;
    uint32 unknown9s[unknown9Count];
    uint32 unknown10Count;
    uint32 unknown10s[unknown10Count];
    uint32 unknown11Count;
    uint32 unknown11s[unknown11Count];
    uint32 unknown12Count;
    uint32 unknown12s[unknown12Count];
    uint32 unknown13Count;
    uint32 unknown13s[unknown13Count];
} world;
```