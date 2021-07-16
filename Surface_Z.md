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
struct SurfaceDatas_Z : ResourceObject_Z
{
    std::uint32_t one;
        // Always 1
};
```
