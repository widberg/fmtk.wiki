[Chum World SURFACE](https://github.com/Jellonator/chum-world/wiki/SURFACE)  
[zouna-templates-docs rat/Surface_Z](https://github.com/CMebaS/zouna-templates-docs/blob/master/templates/rat/Surface_Z.bt)

```cpp
struct Surface_Z : Object_Z
{
    PascalArray<Vec3f> vertices;
    PascalArray<Vec4f> vec4fs;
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
    std::uint32_t surfaceCount;
    struct Surface
    {
        struct Unknown5
        {
            std::uint32_t unknown0;
            std::uint16_t curveIndices[4];
            uint32 surfaceIndex;
            float data[12];
            Mat4f mat;
            std::uint16_t vec4fsIndices[4];
            std::uint16_t unknown3s[17];
            std::uint16_t surfaceIndicesIndex;
        } unknown5;
        std::uint32_t materialAnimCRC32;
    } surfaces[surfaceCount];
    uint32 curveCount;
    struct Curve
    {
        std::uint16_t p1;
        std::uint16_t p2;
        std::uint16_t p1_t;
        std::uint16_t p2_t;
    } curves[curveCount];
    PascalArray<Vec3f> normals;
    PascalArray<Vec3f> vertex9s;
    PascalArray<Vec2f> vertex10s;
    PascalArray<std::uint16_t> surfaceIndices;
    std::uint32_t unknown12Count;
    struct Unknown12
    {
        std::uint8_t data[32];
    } unknown12s[unknown12Count];
    std::uint8_t opt;
    if (opt)
    {
        std::uint32_t polylineCount;
        struct Polyline
        {
            std::uint16_t surfaceIndex;
            std::uint16_t count;
        } polylines[polylineCount];
        std::uint32_t surfaceIndicies1Count;
        std::uint16_t surfaceIndicies1[surfaceIndicies1Count];
        struct Unknown15
        {
            float data[48];
            std::uint32_t unknown0s[4];
        } unknown15;
        std::uint32_t surfaceCount1;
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

```cpp
struct SurfaceDatas_Z : ResourceObject_Z
{
    std::uint32_t one;
        // Always 1
};
```