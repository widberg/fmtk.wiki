[Chum World MESH](https://github.com/Jellonator/chum-world/wiki/MESH)

```cpp
struct Mesh_Z_Header : Object_Z
{
    std::uint32_t nameCRC32;
    std::uint32_t meshDataCRC32;
    float floats[21];
    std::uint32_t u0;
    std::uint16_t u1;
    std::uint16_t u2;
    float u3;
    std::uint32_t u4;
    // ...
    
};
```

```cpp
struct Mesh_Z : Points_Z
{
    std::uint8_t padding[24];
    PascalArray<crc32_t> materialCRC32s;
    std::uint32_t unknown5Count;
    struct Unknown5
    {
        std::uint32_t u0;
        std::uint32_t u1;
        std::uint32_t u2;
        std::uint16_t u3;
        std::uint16_t u4;
        std::uint32_t u5;
        std::uint32_t u6;
        std::uint32_t u7;
        std::uint16_t u8;
        std::uint16_t u9;
    } unknown5s[unknown5Count];
    std::uint32_t unknown6Count;
    struct Unknown6
    {
        std::uint16_t u0;
        std::uint16_t u1;
        std::uint16_t u2;
        std::uint16_t u3;
    } unknown6s[unknown6Count];
    std::uint32_t unknown7Count;
    std::uint32_t subMeshCount;
    struct SubMesh
    {
        std::uint32_t vertexCount;
        std::uint32_t vertexSize;
        std::uint32_t u0;
        std::uint8_t data[vertexCount * vertexSize];
    } subMeshes[subMeshCount];
    std::uint32_t indicesCount;
    struct Indices
    {
        std::uint32_t indexCount;
        std::uint32_t u1;
        std::uint16_t data[indexCount];
    } indices[indicesCount];
    std::uint32_t u0;
    std::uint32_t materialRegionCount;
    struct MaterialRegion
    {
        std::uint8_t data[52];
    } materialRegions[materialRegionCount];
    std::uint32_t unknown1Count;
    struct Unknown1
    {
        float aX;
        float aY;
        float aZ;
        std::uint16_t aFirst;
        std::uint16_t aSecond;
        float bX;
        float bY;
        float bZ;
        std::uint16_t bFirst;
        std::uint16_t bSecond;
    } unknown1s[unknown1Count];
    std::uint32_t pairCount;
    struct Pair
    {
        std::uint16_t first;
        std::uint16_t second;
    } pairs[pairCount];
    std::uint32_t unknown3Count;
    std::uint16_t unknown3s[unknown3Count];
    std::uint32_t strCount;
    struct String
    {
        std::uint32_t strLen;
        char str[strLen];
    } strs[strCount];
    std::uint32_t unknown4Count;
    struct Unknown4
    {
        std::uint16_t u0;
        std::uint32_t u1;
    } unknown4s[unknown4Count];
};
```

```cpp
struct MeshData_Z : ResourceObject_Z
{
    std::uint32_t notTRAFFIC_TMorP_MOTO;
        // bool 0/1
        // 0 for TRAFFIC_TM and P_MOTO
        // 1 for things like THE_INTRO and vehicles
    std::uint32_t zero0;
    std::uint32_t zero1;
    std::uint32_t zero2;
    std::uint32_t zero3;
};
```
