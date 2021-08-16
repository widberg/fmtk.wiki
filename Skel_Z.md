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
        std::uint32_t userDefineCRC32;
        std::uint8_t data[136];
        Mat4f transformation;
        std::uint32_t unknown1;
        std::uint32_t parentIndex;
        std::uint8_t data[16];
        std::uint32_t someName0;
        std::uint32_t someName1;
        std::uint32_t someName2;
        std::uint32_t someName3;
        std::uint32_t someName4;
    } bones[boneCount];
    PascalArray<crc32_t> materialCRC32s;
    PascalArray<crc32_t> meshDataCRC32s;
    PascalArray<PascalArray<std::uint32_t>> animationNodeNamesArrays;
    PascalArray<std::uint32_t> someNames;
    std::uint32_t sphereColBones0Count;
    struct SphereColBone
    {
        Vec3f position;
        float radius;
        Vec3f weight;
    } sphereColBones0[sphereColBones0Count];
    PascalArray<SphereColBone> sphereColBones1;
    std::uint32_t boxColBoneCount;
    struct BoxColBone
    {
        Mat4f mat;
        Vec3f weight;
    } boxColBones[boxColBoneCount];
};
```
