```cpp
struct WorldRef_Z : Object_Z
{
    // thiscall 7AAD40
    std::uint32_t unknown11;
    std::uint32_t unknown12;
    std::uint32_t unknown13;
    std::uint32_t unknown14;
    std::uint32_t unknown15;
    std::uint32_t unknown16;
    PascallArray<std::uint32_t> unknown17s;
    PascalArray<std::uint8_t> unknowns;
    PascalArray<Mat4f> unknown0s;
    // end thiscalls
    std::uint32_t unknown1;
    std::uint32_t unknown2;
    std::uint32_t unknown3;
    std::uint32_t unknown4;
    std::uint32_t unknown5;
    std::uint32_t unknown6;
    std::uint32_t unknown7Count;
    struct Unknown7
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1;
    } unknown7s[unknown7Count];
    PascalArray<std::uint8_t> unknown8s;
    PascalArray<std::uint32_t> unknown9s;
    std::uint32_t zero;
        // Always 0
        // Never read by the game
};
```

```cpp
//------------------------------------------------
//--- 010 Editor v11.0.1 Binary Template
//------------------------------------------------

struct WorldRef_Z
{
    uint32 unknown11;
    uint32 unknown12;
    uint32 unknown13;
    uint32 unknown14;
    uint32 unknown15;
    uint32 unknown16;
    uint32 unknown17Count;
    uint32 unknown17s[unknown17Count];
    uint32 unknownCount;
    byte unknowns[unknownCount];
    uint32 unknown0Count;
    float unknown0s[unknown0Count * 16];
    uint32 unknown1;
    uint32 unknown2;
    uint32 unknown3;
    uint32 unknown4;
    uint32 unknown5;
    uint32 unknown6;
    uint32 unknown7Count;
    struct Unknown7
    {
        uint32 unknown0;
        uint32 unknown1;
    } unknown7s[unknown7Count];
    uint32 unknown8Count;
    byte unknown8s[unknown8Count];
    uint32 unknown9Count;
    uint32 unknown9s[unknown9Count];
    uint32 zero;
} worldref;
```