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
        Mat4f transformation;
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
    PascalArray<PascalArray<std::uint32_t>> unknown2;
    PascalArray<std::uint32_t> unknown3;
    std::uint32_t sphereColBones0Count;
    struct SphereColBone
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1;
        std::uint32_t unknown2;
        std::uint32_t unknown3;
        std::uint32_t unknown4;
        std::uint32_t unknown5;
        std::uint32_t unknown6;
    } sphereColBones0[sphereColBones0Count];
    PascalArray<SphereColBone> sphereColBones1;
    std::uint32_t boxColBoneCount;
    struct BoxColBone
    {
        std::uint32_t data[16];
        std::uint32_t unknown0;
        std::uint32_t unknown1;
        std::uint32_t unknown2;
    } boxColBones[boxColBoneCount];
};
```
