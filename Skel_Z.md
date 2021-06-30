```cpp
struct Skel_Z : ResourceObject_Z
{
    std::uint32_t u0;
    float u1;
    float u2;
    float u3;
    float u4;
    std::uint32_t boneCount;
    struct Bone
    {
        std::uint32_t unknown0;
        std::uint8_t data[136];
        Mat4f mat;
        std::uint32_t unknown1;
        std::uint32_t parentIndex;
        std::uint8_t data[16];
        std::uint32_t unknown2;
        std::uint32_t unknown3;
        std::uint32_t unknown4;
        std::uint32_t unknown5;
        std::uint32_t unknown6;
    } bones[boneCount];
    PascalArray<crc32_t> materialCRC32s;
    PascalArray<crc32_t> meshDataCRC32s;
    std::uint32_t somethingCount;
    struct Something
    {
        PascalArray<std::uint32_t> data;
    } somethings[somethingCount];
    PascalArray<std::uint32_t> unknown3;
    std::uint32_t unknown4Count;
    struct Unknown4
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1;
        std::uint32_t unknown2;
        std::uint32_t unknown3;
        std::uint32_t unknown4;
        std::uint32_t unknown5;
        std::uint32_t unknown6;
    } unknown4s[unknown4Count];
    PascalArray<Unknown4> unknown1s;
    std::uint32_t unknown2Count;
    struct Unknown2
    {
        std::uint32_t data[16];
        std::uint32_t unknown0;
        std::uint32_t unknown1;
        std::uint32_t unknown2;
    } unknown2s[unknown2Count];
};
```
