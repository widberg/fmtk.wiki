```cpp
struct Animation_Z : ResourceObject_Z
{
    float a;
    float b;
    std::uint16_t c;
    struct AnimationNode
    {
        std::uint16_t animationNodeFlag;
        PascalArray<Vec3f> keyframerRot;
        std::uint32_t keyframerBezierRotCount;
        struct KeyframerBezierRot
        {
            std::uint8_t data[10][4];
        } keyframerBezierRot[keyframerBezierRotCount];
        std::uint16_t keyframerVec3fComps0flag;
        std::uint32_t keyframerVec3fComps0Count;
        struct KeyframerVec3fComp
        {
           struct Unknown
           {
                std::uint32_t unknown0;
                std::uint32_t unknown1;
            } unknowns[3];
        } keyframerVec3fComps0[keyframerVec3fComps0Count];
        std::uint16_t keyframerVec3fComps1flag;
        PascalArray<KeyframerVec3fComp> keyframerVec3fComps1;
        std::uint32_t keyframerMessageCount;
        struct KeyframerMessage
        {
            std::uint32_t unknown0;
            std::uint32_t unknown1Count;
            struct Unknown1
            {
               std::uint32_t unknown0;
               std::uint32_t unknown1;
               std::uint32_t unknown2;
               std::uint32_t unknown3;
               std::uint32_t unknown4;
            } unknown1s[unknown1Count];
        } keyframerMessages[keyframerMessageCount];
    } animationNode;
    struct AnimationMaterial
    {
        std::uint16_t keyframerFloatComps0flag;
        std::uint32_t keyframerFloatComps05Count;
        struct KeyframerFloatComp
        {
           std::uint32_t unknown0;
           std::uint32_t unknown1;
           std::uint32_t unknown2;
        } keyframerFloatComps0[keyframerFloatComps0Count];
        std::uint16_t keyframerFloatComps1flag;
        PascalArray<KeyframerFloatComp> keyframerFloatComps1;
        std::uint16_t keyframerVec3fComps0flag;
        PascalArray<KeyframerVec3fComp> keyframerVec3fComps0;
        std::uint16_t keyframerVec3fComps1flag;
        PascalArray<KeyframerVec3fComp> keyframerVec3fComps1;
        std::uint16_t keyframerFloatComps2flag;
        PascalArray<KeyframerFloatComp> keyframerFloatComps2;
    } animationMaterial;
    struct AnimationMesh
    {
        std::uint16_t keyframerFloatCompflag;
        PascalArray<KeyframerFloatComp> keyframerFloatComp;
    } animationMesh;
    struct AnimationMorph
    {
        std::uint16_t keyframerFloatCompflag;
        PascalArray<KeyframerFloatComp> keyframerFloatComp;
    } animationMorph;
    std::uint32_t unknown12Count;
    struct Unknown12
    {
       std::uint32_t unknown0;
       std::uint32_t unknown1;
       std::uint32_t unknown2;
       std::uint32_t unknown3;
       std::uint32_t unknown4;
       std::uint32_t unknown5;
       std::uint32_t unknown6;
    } unknown12s[unknown12Count];
    std::uint32_t unknown13Count;
    struct Unknown13
    {
       std::uint32_t unknown0;
       std::uint32_t unknown1;
       std::uint32_t unknown2;
       std::uint32_t unknown3;
       std::uint32_t unknown4;
       std::uint32_t unknown5;
       std::uint32_t unknown6;
    } unknown13s[unknown13Count];
    std::uint32_t unknown14Count;
    struct Unknown14
    {
       std::uint32_t unknown0;
       std::uint32_t unknown1;
       std::uint32_t unknown2;
    } unknown14s[unknown14Count];
    std::uint32_t unknown15Count;
    Unknown14 unknown15s[unknown15Count];
};
```

```cpp
//------------------------------------------------
//--- 010 Editor v11.0.1 Binary Template
//------------------------------------------------

struct Animation_Z
{
    float a;
    float b;
    uint16 c;
    uint16 d;
    uint32 vectorCount;
    float vectors[vectorCount * 3];
    uint32 unknown0Count;
    struct Unknown0
    {
        byte data[10 * 4];
    } unknown0s[unknown0Count];
    uint16 unknown2flag;
    uint32 unknown2Count;
    struct Unknown2
    {
       struct Unknown
       {
           uint32 unknown0;
           uint32 unknown1;
       } unknowns[3];
    } unknown2s[unknown2Count];
    uint16 unknown3flag;
    uint32 unknown3Count;
    Unknown2 unknown3s[unknown3Count];
    uint32 unknown4Count;
    struct Unknown4
    {
        uint32 unknown0;
        uint32 unknown1Count;
        struct Unknown1
        {
           uint32 unknown0;
           uint32 unknown1;
           uint32 unknown2;
           uint32 unknown3;
           uint32 unknown4;
        } unknown1s[unknown1Count];
    } unknown4s[unknown4Count];
    uint16 unknown5flag;
    uint32 unknown5Count;
    struct Unknown5
    {
       uint32 unknown0;
       uint32 unknown1;
       uint32 unknown2;
    } unknown5s[unknown5Count];
    uint16 unknown6flag;
    uint32 unknown6Count;
    Unknown5 unknown6s[unknown6Count];
    uint16 unknown7flag;
    uint32 unknown7Count;
    Unknown2 unknown7s[unknown7Count];
    uint16 unknown8flag;
    uint32 unknown8Count;
    Unknown2 unknown8s[unknown8Count];
    uint16 unknown9flag;
    uint32 unknown9Count;
    Unknown5 unknown9s[unknown9Count];
    uint16 unknown10flag;
    uint32 unknown10Count;
    Unknown5 unknown10s[unknown10Count];
    uint16 unknown11flag;
    uint32 unknown11Count;
    Unknown5 unknown11s[unknown11Count];
    uint32 unknown12Count;
    struct Unknown12
    {
       uint32 unknown0;
       uint32 unknown1;
       uint32 unknown2;
       uint32 unknown3;
       uint32 unknown4;
       uint32 unknown5;
       uint32 unknown6;
    } unknown12s[unknown12Count];
    uint32 unknown13Count;
    struct Unknown13
    {
       uint32 unknown0;
       uint32 unknown1;
       uint32 unknown2;
       uint32 unknown3;
       uint32 unknown4;
       uint32 unknown5;
       uint32 unknown6;
    } unknown13s[unknown13Count];
    uint32 unknown14Count;
    struct Unknown14
    {
       uint32 unknown0;
       uint32 unknown1;
       uint32 unknown2;
    } unknown14s[unknown14Count];
    uint32 unknown15Count;
    struct Unknown15
    {
       uint32 unknown0;
       uint32 unknown1;
       uint32 unknown2;
    } unknown14s[unknown15Count];
} animation;
```