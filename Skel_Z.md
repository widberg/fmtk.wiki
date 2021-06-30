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
        std::uint8_t data[140];
        Mat4f mat;
        std::uint32_t unknown;
        std::uint32_t parentIndex;
        std::uint8_t data[36];
    } bones[boneCount];
    PascalArray<crc32_t> materialCRC32s;
    PascalArray<crc32_t> meshDataCRC32s;
    std::uint32_t somethingCount;
    struct Something
    {
        std::uint32_t count;
        std::uint32_t data[count];
    } somethings[somethingCount];
    std::uint32_t unknown3Count;
    std::uint32_t unknown4Count;
    std::uint32_t unknown1Count;
    struct Unknown1
    {
        std::uint8_t data[28];
    } unknown1s[unknown1Count];
    std::uint32_t unknown2Count;
    struct Unknown2
    {
        std::uint8_t data[76];
    } unknown2s[unknown2Count];
};
```
