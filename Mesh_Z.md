[Chum World MESH](https://github.com/Jellonator/chum-world/wiki/MESH)

```cpp
struct Mesh_Z_Header : Object_Z
{
    Object_Z objectHeader;
    PascalArray<crc32_t> crc32s;
    std::uint32_t unknown0;
    std::uint32_t unknown1;
    std::uint32_t unknown2;
    std::uint32_t unknown3Count;
    struct Unknown3
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1;
        std::uint32_t unknown2;
        std::uint32_t unknown3;
        std::uint32_t unknown4;
        std::uint32_t unknown5;
    } unknown3s[unknown3Count];
    std::uint32_t unknown4Count;
    struct Unknown4
    {
        std::uint8_t unknown0s[64];
        std::uint32_t unknown1;
        std::uint32_t unknown2;
    } unknown4s[unknown4Count];
};
```

```cpp
struct Mesh_Z : Points_Z
{
    PascalArray<Vec3f> vecs;
    std::uint32_t unknown0Count;
    struct Unknown0
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1;
        std::uint32_t unknown2;
        std::uint32_t unknown3;
    } unknown0s[unknown0Count];
    std::uint32_t unknown1Count;
    struct Unknown1
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1;
    } unknown1s[unknown1Count];
    PascalArray<Vec3f> vertices1;
    std::uint32_t unknown2Count;
    struct Unknown2
    {
        PascalArray<std::uint16_t> unknown0s;
        std::uint32_t unknown1;
        std::uint32_t unknown2;
    } unknown2s[unknown2Count];
    if (someHeaderValue)
    {
        PascalArray<std::uint32_t> unknown3s;
    }
    std::uint32_t unknown4Count;
    struct Unknown4
    {
        std::uint32_t unknown0Count;
        struct Unknown0
        {
            std::uint32_t unknown0;
            std::uint32_t unknown1;
        } unknown0s[unknown0Count];
    } unknown4s[unknown4Count];
    PascalArray<crc32_t> materialCRC32s;
    std::uint32_t unknown6Count;
    struct Unknown6
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1;
        std::uint32_t unknown2;
        std::uint32_t unknown3;
        std::uint32_t unknown4;
        std::uint32_t unknown5;
        std::uint32_t unknown6;
        std::uint32_t unknown7;
        std::uint32_t unknown8;
        std::uint32_t unknown9;
    } unknown6s[unknown6Count];
    std::uint32_t unknown7Count;
    struct Unknown7
    {
        std::uint16_t unknown0;
        std::uint16_t unknown1;
        std::uint16_t unknown2;
        std::uint16_t unknown3;
    } unknown7s[unknown7Count];
    std::uint32_t unknown8Count;
    struct Unknown8
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1;
        std::uint32_t unknown2;
        std::uint32_t unknown3;
        std::uint32_t unknown4;
        std::uint32_t unknown5;
        std::uint32_t unknown6;
        std::uint32_t unknown7;
        std::uint32_t unknown8;
        std::uint32_t unknown9;
    } unknown8s[unknown8Count];
    std::uint32_t subMeshCount;
    struct SubMesh
    {
        std::uint32_t vertexCount;
        std::uint32_t vertexSize;
        std::uint32_t vertexGroupCRC32;
        std::uint8_t data[vertexCount * vertexSize];
    } subMeshes[subMeshCount];
    std::uint32_t indicesCount;
    struct Indices
    {
        std::uint32_t indexCount;
        std::uint32_t vertexGroupCRC32;
        std::uint16_t data[indexCount];
    } indices[indicesCount];
    std::uint32_t unknown11Count;
    struct Unknown11
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1;
        std::uint32_t unknown2;
        std::uint32_t unknown3;
        std::uint32_t unknown4;
        std::uint32_t unknown5;
        std::uint32_t unknown6;
        std::uint32_t unknown7;
        std::uint32_t unknown8;
        std::uint32_t unknown9;
        std::uint32_t unknown10;
        std::uint32_t unknown11;
        std::uint32_t unknown12;
        std::uint32_t unknown13;
        std::uint32_t unknown14;
    } unknown11s[unknown11Count];
    std::uint32_t unknown13Count;
    struct Unknown13
    {
        std::uint32_t unknown0s[12];
        std::uint32_t unknown1Count;
        struct Unknown1
        {
            std::uint32_t unknown0;
            std::uint32_t unknown1;
            std::uint32_t unknown2;
            std::uint32_t unknown3;
            std::uint32_t unknown4;
            std::uint32_t unknown5;
            std::uint32_t unknown6;
        } unknown1s[unknown1Count];
    } unknown13s[unknown13Count];
    std::uint32_t unknown16Count;
    struct Unknown16
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1;
        std::uint32_t unknown2;
        std::uint32_t unknown3;
        std::uint32_t unknown4;
        std::uint32_t unknown5;
        std::uint32_t unknown6;
        std::uint32_t unknown7;
    } unknown16s[unknown16Count];
    std::uint32_t pairCount;
    struct Pair
    {
        std::uint16_t first;
        std::uint16_t second;
    } pairs[pairCount];
    PascalArray<std::uint16_t> unknown18s;
    std::uint32_t unknown14Count;
    struct Unknown14
    {
        PascalArray<std::uint8_t> name;
        std::uint32_t unknown1;
        std::uint16_t unknown2;
        PascalArray<std::uint16_t> unknown4s;
        std::uint32_t unknown15Count;
        struct Unknown15
        {
                std::uint32_t unknown0;
                std::uint32_t unknown1;
                std::uint32_t unknown2;
                std::uint32_t unknown3;
        } unknown15s[unknown15Count];
    } unknown14s[unknown14Count];
    std::uint32_t unknown12Count;
    struct Unknown12
    {
        std::uint16_t u0;
        std::uint32_t u1;
    } unknown12s[unknown12Count];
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
