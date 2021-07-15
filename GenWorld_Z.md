```cpp
struct GenWorld_Z : Object_Z
{
    std::uint32_t unknown0;
    std::uint32_t unknown1;
    std::uint32_t unknown2;
    PascalArray<std::uint32_t> unknown3s;
    PascalArray<std::uint32_t> unknown4s;
    PascalArray<std::uint32_t> unknown5s;
    std::uint32_t unknown6;
    std::uint32_t unknown7Count;
    struct Unknown7
    {
        PascalArray<std::uint8_t> unknown0s;
        PascalArray<PascalArray<std::uint32_t>> unknown1s;
    } unknown7s[unknown7Count];
    std::uint32_t unknown8Count;
    struct Unknown8
    {
        std::uint32_t unknown0;
        std::uint8_t data[127];
    } unknown8s[unknown8Count];
    PascalArray<Mat4f> mats;
    std::uint32_t unknown10Count;
    struct Unknown10
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1s[8];
        std::uint32_t unknown2;
        std::uint32_t unknown3;
        std::uint32_t unknown4;
    } unknown10s[unknown10Count];
    std::uint32_t unknown11Count;
    struct Unknown11
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1;
    } unknown11s[unknown11Count];
    std::uint32_t unknown12Count;
    struct Unknown12
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1;
    } unknown12s[unknown12Count];
    std::uint32_t unknown13Count;
    struct Unknown13
    {
        std::uint8_t unknown0s[32];
        PascalArray<std::uint32_t> unknown1;
    } unknown13s[unknown13Count];
};
```

```cpp
//------------------------------------------------
//--- 010 Editor v11.0.1 Binary Template
//------------------------------------------------

struct GenWorld_Z
{
    uint32 unknown0;
    uint32 unknown1;
    uint32 unknown2;
    uint32 unknown3Count;
    uint32 unknown3s[unknown3Count];
    uint32 unknown4Count;
    uint32 unknown4s[unknown4Count];
    uint32 unknown5Count;
    uint32 unknown5s[unknown5Count];
    uint32 unknown6;
    uint32 unknown7Count;
    struct Unknown7
    {
        uint32 unknown10Count;
        byte unknown0s[unknown10Count];
        uint32 unknown1Count;
        struct Unknown1
        {
            uint32 unknown3Count;
            uint32 unknown3s[unknown3Count];
        } unknown1s[unknown1Count];
    } unknown7s[unknown7Count] <optimize=false>;
    uint32 unknown8Count;
    struct Unknown8
    {
        uint32 unknown0;
        byte data[127];
    } unknown8s[unknown8Count];
    uint32 matCount;
    float mats[matCount * 16];
    uint32 unknown10Count;
    struct Unknown10
    {
        uint32 unknown0;
        uint32 unknown1s[8];
        uint32 unknown2;
        uint32 unknown3;
        uint32 unknown4;
    } unknown10s[unknown10Count];
    uint32 unknown11Count;
    struct Unknown11
    {
        uint32 unknown0;
        uint32 unknown1;
    } unknown11s[unknown11Count];
    uint32 unknown12Count;
    struct Unknown12
    {
        uint32 unknown0;
        uint32 unknown1;
    } unknown12s[unknown12Count];
    uint32 unknown13Count;
    struct Unknown13
    {
        byte unknown0s[32];
        uint32 unknown1Count;
        uint32 unknown1s[unknown1Count];
    } unknown13s[unknown13Count] <optimize=false>;
} genworld;
```
