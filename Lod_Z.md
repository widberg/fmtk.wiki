[Chum World LOD](https://github.com/Jellonator/chum-world/wiki/LOD)

```cpp
struct Lod_Z : Object_Z
{
    std::uint32_t unknown0Count;
    struct Unknown0
    {
        float a;
        float b;
        float c;
        float d;
        std::uint32_t e;
        float f;
    } unknown0s[unknown0Count];
    std::uint32_t unknown1Count;
    struct Unknown1
    {
        Mat4f transformation;
        std::uint32_t q;
        float r;
    } unknown1s[unknown1Count];
    std::uint32_t unknown2;
    std::uint32_t unknown3;
    float u0;
    PascalArray<crc32_t> skinCRC32s;
    std::uint32_t u1;
    std::uint32_t unknown2Option;
    if (unknown2Option != 0)
    {
        std::uint32_t unknown2Count;
        struct Unknown2
        {
            std::uint32_t soundEntryCount;
            struct SoundEntry
            {
                std::uint32_t id;
                std::uint32_t soundCRC32;
            } soundEntries[soundEntryCount];
        } unknown2s[unknown2Count];
    }
    std::uint32_t unknown4Option;
    if (unknown4Option != 0)
    {
        std::uint32_t unknown4Count;
        struct Unknown4
        {
            std::uint32_t a;
            std::uint32_t b;
        } unknown4s[unknown4Count];
    }
    std::uint32_t unknown5;
};
```

```cpp
struct LodData_Z : ResourceObject_Z
{
    std::uint8_t unknownByte0;
    std::uint8_t unknownByte1;
    std::uint8_t zeroByte0;
    std::uint8_t zeroByte0;
    std::uint32_t crc32Count;
    std::uint32_t crc32s[crc32Count];
    std::uint32_t zero0;
    std::uint8_t hasMore;
    if (hasMore)
    {
        std::uint8_t padding[24];
            // 0xFF
        std::uint32_t u1;
        std::uint32_t zero1;
        std::uint32_t u2;
        std::uint32_t zero2;
        std::uint32_t zero3;
        std::uint32_t zero4;
        float scaleX;
        float scaleY;
        float scaleZ;
        std::uint32_t zero5;
        std::uint32_t zero6;
        std::uint32_t zero7;
        std::uint32_t u6;
        std::uint32_t zero8;
        std::uint32_t zero9;
        std::uint32_t zero10;
        std::uint32_t zero11;
    }
};
```
