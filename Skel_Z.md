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
        float unknown1;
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

```cpp
//------------------------------------------------
//--- 010 Editor v11.0.1 Binary Template
//------------------------------------------------

struct Skel_Z
{
    uint32 u0;
    float u1;
    float u2;
    float u3;
    float u4;
    uint32 boneCount;
    struct Bone
    {
        uint32 userDefineCRC32;
        float quat[4];
        float vec0[3];
        uint32 boneFlags;
        float vec1[3];
        uint32 childBonesBegin;
        float vec2[3];
        uint32 someMatPtr0;
        float vec3[3];
        uint32 someMatPtr1;
        float vec4[3];
        uint32 someMatPtr2;
        float quat1[4];
        float vec5[3];
        uint32 parentBonePtr;
        float vec6[3];
        uint32 someBonePtr;
        float vec7[3];
        uint32 childBonePtr;
        float transformation[16];
        int32 parentIndex;
        int32 childBonesIndexBegin;
        int32 childBonesIndexEnd;
        int32 someBoneIndex;
        uint32 someBoneName;
    } bones[boneCount];
    uint32 materialCRC32Count;
    uint32 materialCRC32s[materialCRC32Count];
    uint32 meshDataCRC32Count;
    uint32 meshDataCRC32s[meshDataCRC32Count];
    uint32 unknown0Count;
    struct Unknown0
    {
        uint32 animationNodeNamesArrayCount;
        uint32 animationNodeNamesArrays[animationNodeNamesArrayCount];
    } unknown0s[unknown0Count] <optimize=false>;
    uint32 someNameCount;
    uint32 someNames[someNameCount];
    uint32 sphereColBones0Count;
    struct SphereColBone
    {
        float position[3];
        float radius;
        float weight[3];
    } sphereColBones0[sphereColBones0Count];
    uint32 sphereColBones1Count;
    SphereColBone sphereColBones1[sphereColBones1Count];
    uint32 boxColBoneCount;
    struct BoxColBone
    {
        float mat[16];
        float weight[3];
    } boxColBones[boxColBoneCount];
} skel;
```