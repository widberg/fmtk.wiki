[Chum World SURFACE](https://github.com/Jellonator/chum-world/wiki/SURFACE)

```cpp
struct Surface_Z : Object_Z
{
    PascalArray<Vec3f> vertices;
    PascalArray<Quat> unknown1s;
    std::uint32_t unknown2Count;
    struct Unknown2
    {
        std::uint8_t data[32];
    } unknown2s[unknown2Count];
    std::uint32_t unknown3Count;
    struct Unknown3
    {
        std::uint8_t data[32];
    } unknown3s[unknown3Count];
    std::uint32_t unknown4Count;
    struct Unknown4
    {
        struct Unknown5
        {
            std::uint32_t unknown0;
            std::uint16_t unknown1;
            std::uint16_t unknown2;
            std::uint32_t unknown3;
            std::uint32_t unknown4;
            std::uint32_t data[11];
            Mat4f mat;
            std::uint32_t data[11];
        } unknown5;
        std::uint32_t materialAnimCRC32;
    } unknown4s[unknown4Count];
    std::uint32_t unknown7Count;
    struct Unknown7
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1;
    } unknown7s[unknown7Count];
    PascalArray<Vec3f> vertex8s;
    PascalArray<Vec3f> vertex9s;
    PascalArray<Vec2f> vertex10s;
    std::uint32_t unknown11Count;
    struct Unknown11
    {
        std::uint16_t unknown0;
    } unknown11s[unknown11Count];
    std::uint32_t unknown12Count;
    struct Unknown12
    {
        std::uint8_t data[32];
    } unknown12s[unknown12Count];
    std::uint8_t opt;
    if (opt)
    {
        PascalArray<std::uint32_t> unknown13s;
        PascalArray<std::uint16_t> unknown14s;
        struct Unknown15
        {
            std::uint32_t data[52];
        } unknown15;
        std::uint32_t unknown16Count;
    }
};
```

```cpp
//------------------------------------------------
//--- 010 Editor v11.0.1 Binary Template
//------------------------------------------------

struct Surface_Z
{
    uint32 vertexCount;
    float vertices[vertexCount * 3];
    uint32 quatCount;
    float quats[quatCount * 4];
    uint32 unknown2Count;
    struct Unknown2
    {
        byte data[32];
    } unknown2s[unknown2Count];
    uint32 unknown3Count;
    struct Unknown3
    {
        byte data[32];
    } unknown3s[unknown3Count];
    uint32 surfaceCount;
    struct Surface
    {
        struct Unknown4Unknown5
        {
            uint32 unknown0;
            uint16 curveIndices[4];
            uint32 surfaceIndex;
            float data[12];
            float mat[16];
            uint16 quatsIndices[4];
            uint16 unknown3s[17];
            uint16 surfaceIndicesIndex;
        } unknown5;
        uint32 materialAnimCRC32;
    } surfaces[surfaceCount];
    uint32 curveCount;
    struct Curve
    {
        uint16 p1;
        uint16 p2;
        uint16 p1_t;
        uint16 p2_t;
    } curves[curveCount];
    uint32 normalCount;
    struct Normal
    {
        float x;
        float y;
        float z;
    } normals[normalCount];
    uint32 unknown9Count;
    struct Unknown9
    {
        float unknown0;
        float unknown1;
        float unknown2;
    } unknown9s[unknown9Count];
    uint32 unknown10Count;
    struct Unknown10
    {
        float unknown0;
        float unknown1;
    } unknown10s[unknown10Count];
    uint32 surfaceIndexCount;
    uint16 surfaceIndices[surfaceIndexCount];
    uint32 unknown12Count;
    struct Unknown12
    {
        byte data[32];
    } unknown12s[unknown12Count];
    byte opt;
    if (opt)
    {
        uint32 polylineCount;
        struct Polyline
        {
            uint16 surfaceIndex;
            uint16 count;
        } polylines[polylineCount];
        uint32 surfaceIndicies1Count;
        uint16 surfaceIndicies1[surfaceIndicies1Count];
        struct Unknown15
        {
            float data[52];
        } unknown15;
        uint32 surfaceCount1;
    }
} surface;
```
