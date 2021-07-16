```cpp
struct SplineGraph_Z : Object_Z
{
    PascalArray<Vec3f> vecs;
        // size equals unknown7s.count, unknown8s.count
    std::uint32_t unknown1Count;
        // size equals unknown9.count
    struct Unknown1
    {
        struct Unknown
        {
            std::uint16_t unknown0;
            std::uint16_t unknown1;
            std::uint16_t unknown2;
            std::uint16_t unknown3;
            std::uint16_t unknown4;
            std::uint16_t unknown5;
            float floats[12];
        } unknowns[4];
    } unknown1s[unknown1Count];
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
