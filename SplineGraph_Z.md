[ImFUEL SplineGraph_Z](https://github.com/widberg/ImFUEL/blob/master/patterns/SplineGraph_Z.hexpat)

```cpp
struct SplineGraph_Z : Object_Z {
    PascalArray<Vec3f> vecs;
        // size equals unknown7s.count, unknown8s.count
    PascalArray<struct Unknown1 {
        struct Unknown {
            std::uint16_t unknown0;
            std::uint16_t unknown1;
            std::uint16_t unknown2;
            std::uint16_t unknown3;
            std::uint16_t unknown4;
            std::uint16_t unknown5;
            float floats[12];
        } unknowns[4];
    }> unknown1s;
        // size equals unknown9.count
    float unknown2;
        // [0, 1]
    float unknown3;
        // [0, 1]
    float unknown4;
        // [0, 1]
    float unknown5;
        // [0, 1]
    float unknown6;
        // [0, 1]
    PascalArray<std::uint32_t> unknown7s;
        // size equals unknown0s.count, unknown8s.count
        // filled with 0s
    PascalArray<PascalArray<std::uint8_t>> unknown8s;
        // size equals unknown0s.count, unknown8s.count
        // filled with 0s
    PascalArray<PascalArray<std::uint8_t>> unknown9s;
        // size equals unknown1Count
        // filled with 0s
};
```

```cpp
//------------------------------------------------
//--- 010 Editor v11.0.1 Binary Template
//------------------------------------------------

struct SplineGraph_Z
{
    uint32 unknown0Count;
    float unknown0s[unknown0Count * 3];
    uint32 unknown1Count;
    struct Unknown1
    {
        struct Unknown
        {
            uint16 unknown0;
            uint16 unknown1;
            uint16 unknown2;
            uint16 unknown3;
            uint16 unknown4;
            uint16 unknown5;
            float data[12];
        } unknowns[4];
    } unknown1s[unknown1Count];
    float unknown2;
    float unknown3;
    float unknown4;
    float unknown5;
    float unknown6;
    uint32 unknown7Count;
    uint32 unknown7s[unknown7Count];
    uint32 unknown8Count;
    struct Unknown8
    {
        uint32 unknownCount;
        byte unknown[unknownCount];
    } unknown8s[unknown8Count];
    uint32 unknown9Count;
    Unknown8 unknown9s[unknown9Count];
} splinegraph;
```