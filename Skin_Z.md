[Chum World SKIN](https://github.com/Jellonator/chum-world/wiki/SKIN)

```cpp
struct Skin_Z : Object_Z
{
    PascalArray<crc32_t> meshCRC32s;
    std::uint32_t u0;
    std::uint32_t u1;
    std::uint32_t u2;
    std::uint32_t u3;
    float oneAndAHalf;
    std::uint32_t dataCount;
    std::uint32_t skinSectionCount;
    struct SkinSection
    {
        std::uint32_t skinSubsectionCount;
        struct SkinSubsection
        {
            crc32_t vertexGroupCRC32;
            crc32_t unknownCRC320;
            crc32_t unknownCRC321;
            crc32_t unknownCRC322;
            std::uint32_t data[dataCount];
        } skinSubsections[skinSubsectionCount];
    } skinSections[skinSectionCount];
};
```
