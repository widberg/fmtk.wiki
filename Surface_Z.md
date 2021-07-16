[Chum World SURFACE](https://github.com/Jellonator/chum-world/wiki/SURFACE)

```cpp
struct Surface_Z : Object_Z
{
    PascalArray<Vec3f> vertices;
    PascalArray<Quat> unknown1s;
    std::uint32_t unknown2Count;
    struct Unknown2
    {
        std::uint8_t data[32];
    } unknown2s[unknown2Count];
    std::uint32_t unknown3Count;
    struct Unknown3
    {
        std::uint8_t data[32];
    } unknown3s[unknown3Count];
    std::uint32_t unknown4Count;
    struct Unknown4
    {
        struct Unknown5
        {
            std::uint32_t unknown0;
            std::uint16_t unknown1;
            std::uint16_t unknown2;
            std::uint32_t unknown3;
            std::uint32_t unknown4;
            std::uint32_t data[11];
            Mat4f mat;
            std::uint32_t data[11];
        } unknown5;
        std::uint32_t materialAnimCRC32;
    } unknown4s[unknown4Count];
    std::uint32_t unknown7Count;
    struct Unknown7
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1;
    } unknown7s[unknown7Count];
    PascalArray<Vec3f> vertex8s;
    PascalArray<Vec3f> vertex9s;
    PascalArray<Vec2f> vertex10s;
    std::uint32_t unknown11Count;
    struct Unknown11
    {
        std::uint16_t unknown0;
    } unknown11s[unknown11Count];
    std::uint32_t unknown12Count;
    struct Unknown12
    {
        std::uint8_t data[32];
    } unknown12s[unknown12Count];
    std::uint8_t opt;
    if (opt)
    {
        PascalArray<std::uint32_t> unknown13s;
        PascalArray<std::uint16_t> unknown14s;
        struct Unknown15
        {
            std::uint32_t data[52];
        } unknown15;
        std::uint32_t unknown16Count;
    }
};
```

```cpp
//------------------------------------------------
//--- 010 Editor v11.0.1 Binary Template
//------------------------------------------------

struct Surface_Z
{
    uint32 vertexCount;
    float vertices[vertexCount * 3];
    uint32 quatCount;
    float quats[quatCount * 4];
    uint32 unknown2Count;
    struct Unknown2
    {
        byte data[32];
    } unknown2s[unknown2Count];
    uint32 unknown3Count;
    struct Unknown3
    {
        byte data[32];
    } unknown3s[unknown3Count];
    uint32 unknown4Count;
    struct Unknown4
    {
        struct Unknown4Unknown5
        {
            uint32 data[43];
        } unknown5;
        uint32 unknown6;
    } unknown4s[unknown4Count];
    uint32 unknown7Count;
    struct Unknown7
    {
        uint32 unknown0;
        uint32 unknown1;
    } unknown7s[unknown7Count];
    uint32 unknown8Count;
    struct Unknown8
    {
        uint32 unknown0;
        uint32 unknown1;
        uint32 unknown2;
    } unknown8s[unknown8Count];
    uint32 unknown9Count;
    struct Unknown9
    {
        uint32 unknown0;
        uint32 unknown1;
        uint32 unknown2;
    } unknown9s[unknown9Count];
    uint32 unknown10Count;
    struct Unknown10
    {
        uint32 unknown0;
        uint32 unknown1;
    } unknown10s[unknown10Count];
    uint32 unknown11Count;
    struct Unknown11
    {
        uint16 unknown0;
    } unknown11s[unknown11Count];
    uint32 unknown12Count;
    struct Unknown12
    {
        byte data[32];
    } unknown12s[unknown12Count];
    byte opt;
    if (opt)
    {
        uint32 unknown13Count;
        uint32 unknown13s[unknown13Count];
        uint32 unknown14Count;
        uint16 unknown14s[unknown14Count];
        struct Unknown15
        {
            uint32 data[52];
        } unknown15;
        uint32 unknown16Count;
    }
} surface;
```

```cpp
struct SurfaceDatas_Z : ResourceObject_Z
{
    std::uint32_t one;
        // Always 1
};
```
