[Chum World SKIN](https://github.com/Jellonator/chum-world/wiki/SKIN)

```cpp
struct Skin_Z : Object_Z
{
    PascalArray<crc32_t> meshCRC32s;
        // equals skinSectionCount
    std::uint32_t unused0;
    std::uint32_t unused1;
    std::uint32_t unused2;
    std::uint32_t unused3;
    float oneAndAHalf;
    std::uint32_t dataCount;
    std::uint32_t skinSectionCount;
        // equals meshCRC32s.count
    struct SkinSection
    {
        std::uint32_t skinSubsectionCount;
        struct SkinSubsection
        {
            crc32_t vertexGroupCRC32;
            std::uint32_t unknown0;
            std::uint32_t unknown1;
            std::uint32_t unknown2;
            std::uint32_t data[dataCount];
        } skinSubsections[skinSubsectionCount];
    } skinSections[skinSectionCount];
};
```

```cpp
//------------------------------------------------
//--- 010 Editor v11.0.1 Binary Template
//------------------------------------------------
struct Skin_Z
{
    uint32 meshCRC32Count;
    uint32 meshCRC32s[meshCRC32Count];
    uint32 u0;
    uint32 u1;
    uint32 u2;
    uint32 u3;
    float oneAndAHalf;
    uint32 dataCount;
    uint32 skinSectionCount;
    struct SkinSection
    {
        uint32 skinSubsectionCount;
        struct SkinSubsection
        {
            uint32 vertexGroupCRC32;
            uint32 unknown0;
            uint32 unknown1;
            uint32 unknown2;
            uint32 data[dataCount];
        } skinSubsections[skinSubsectionCount];
    } skinSections[skinSectionCount] <optimize=false>;
} skin;
```

```cpp
//------------------------------------------------
//--- 010 Editor v11.0.1 Binary Template
//------------------------------------------------

struct Skin_Z_Alt
{
    uint32 meshCRC32Count;
    uint32 meshCRC32s[meshCRC32Count];
    uint32 u0;
    uint32 u1;
    byte u2;
    float oneAndAHalf;
    uint32 dataCount;
    uint32 skinSectionCount;
    struct SkinSection
    {
        uint32 skinSubsectionCount;
        struct SkinSubsection
        {
            uint32 vertexGroupCRC32;
            uint32 unknown0;
            uint32 unknown1;
            uint32 unknown2;
            uint32 data[dataCount];
        } skinSubsections[skinSubsectionCount];
    } skinSections[skinSectionCount] <optimize=false>;
} skin;
```