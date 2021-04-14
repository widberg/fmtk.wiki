# Information

Items with a `*` after them are currently being investigated.
- [X] means “good enough” not “complete”

14/35 [40.00%]

- [ ] [Animation_Z](#Animation_Z)
- [X] [Binary_Z](#Binary_Z)
- [X] [Bitmap_Z](#Bitmap_Z)
- [ ] [Camera_Z](#Camera_Z)
- [ ] [CollisionVol_Z](#CollisionVol_Z)
- [X] [Fonts_Z](#Fonts_Z)
- [X] [GameObj_Z](#GameObj_Z)
- [ ] [GenWorld_Z](#GenWorld_Z)
- [ ] [GwRoad_Z](#GwRoad_Z)
- [ ] [LightData_Z](#LightData_Z)
- [ ] [Lod_Z](#Lod_Z)
- [ ] [LodData_Z](#LodData_Z)
- [X] [Material_Z](#Material_Z)
- [ ] [MaterialAnim_Z](#MaterialAnim_Z)*
- [X] [MaterialObj_Z](#MaterialObj_Z)
- [ ] [Mesh_Z](#Mesh_Z)
- [X] [MeshData_Z](#MeshData_Z)
- [ ] [Node_Z](#Node_Z)*
- [ ] [Omni_Z](#Omni_Z)*
- [ ] [Particles_Z](#Particles_Z)
- [X] [ParticlesData_Z](#ParticlesData_Z)
- [ ] [RotShape_Z](#RotShape_Z)
- [X] [RotShapeData_Z](#RotShapeData_Z)
- [ ] [Rtc_Z](#Rtc_Z)
- [ ] [Skel_Z](#Skel_Z)
- [ ] [Skin_Z](#Skin_Z)
- [X] [Sound_Z](#Sound_Z)
- [X] [Spline_Z](#Spline_Z)
- [ ] [SplineGraph_Z](#SplineGraph_Z)
- [ ] [Surface_Z](#Surface_Z)
- [X] [SurfaceDatas_Z](#SurfaceDatas_Z)
- [X] [UserDefine_Z](#UserDefine_Z)
- [X] [Warp_Z](#Warp_Z)
- [ ] [World_Z](#World_Z)
- [ ] [WorldRef_Z](#WorldRef_Z)

## Animation_Z

```cpp
struct Animation_Z // 4
{
    std::uint32_t unknownCRC32;
};
```

```cpp
struct Animation_Z_Data
{
    float a;
    float b;
    std::uint16_t c;
    std::uint16_t d;
    std::uint32_t vectorCount;
    struct Vector
    {
        float x;
        float y;
        float z;
    } vectors[vectorCount];
    std::uint32_t u0;
    struct
    {
        std::uint16_t u0;
        std::uint32_t unknownCount;
        struct Unknown
        {
            float a;
            std::uint16_t aData[10];
        } unknowns[unknownCount];
    } stuffs[2];
    std::uint32_t u1;
    // ...
};
```

## Binary_Z

```cpp
struct Binary_Z // 4
{
    std::uint32_t friendlyNameCRC32;
};
```

```cpp
struct Binary_Z_Data
{
    std::uint32_t size;
    std::uint8_t data[size];
};
```

## Bitmap_Z

Additional reading https://docs.microsoft.com/en-us/windows/win32/direct3ddds/dds-header

```cpp
struct Bitmap_Z // 32
{
    std::uint32_t crc32;
    std::uint16_t dwCaps2;
        // Always 0 except for 1 image in SHARED where it's DDSCAPS2_CUBEMAP
    std::uint32_t width;
    std::uint32_t height;
    std::uint32_t dataSize;
    std::uint8_t u1;
        // 0, 53, 60, 181
        // Flag masks:
        //   * 0x80 unused
        //   * 0x20 unused
        //   * 0x10 unused
        //   * 0x8 unused
        //   * 0x4 something
        //   * 0x1 unused
        // If u1 & 0x4 == 0, then some bools are set
    std::uint8_t bitmapType;
    std::uint16_t zero;
        // Always 0
    float u7;
    std::uint8_t dxtVersion0;
    std::uint8_t mipMapCount;
    std::uint8_t u2;
        // Always 4
    std::uint8_t u3;
        // Always 3 except for the SHARED cubmap where it is 0
    std::uint8_t dxtVersion1;
    std::uint8_t u4;
        // 0, 1, 2
        // If 1 some variable is ORed with 0x40
        // If 2 is ORed with 0x20
        // Else nothing
        // Masked with 0x1f
};
```

```cpp
struct Bitmap_Z_Data
{
    std::uint8_t data[];
        // DXT1 or DXT5 compressed image data based on bitmapType
};
```

Alternate format:

```cpp
struct Bitmap_Z // 13
{
    std::uint32_t crc32;
    std::uint32_t zero0;
    std::uint8_t u3;
        // Always 3
    std::uint8_t dxtVersion0;
        // 16, 14, 7
    std::uint8_t u4;
        // 0, 2
    std::uint16_t zero1;
};
```

```cpp
struct Bitmap_Z_Data
{
    // HEADER STUFF
    // Values in the original Bitmap_Z that aren't in the alternate
    std::uint8_t data[];
        // DXT1 or DXT5 compressed image data based on bitmapType
};
```

## Camera_Z

```cpp
struct Camera_Z // 98
{
    std::uint32_t nameCRC32;
    std::uint32_t u0;
    float floats[21];
    std::uint32_t u1;
    std::uint16_t u2;
};
```

```cpp
struct Camera_Z // 102
{
    std::uint32_t nameCRC32;
    std::uint32_t u0;
    float floats[22];
    std::uint32_t u1;
    std::uint16_t u2;
};
```

```cpp
struct Camera_Z_Data
{
    float x;
    float zero;
    std::uint32_t nodeCRC32;
};
```

## CollisionVol_Z

```cpp
struct CollisionVol_Z // 98
{
    std::uint32_t nameCRC32;
    std::uint32_t u0;
    float floats[21];
    std::uint32_t u1;
    std::uint16_t u2;
};
```

```cpp
struct CollisionVol_Z
{
    std::uint32_t u0;
    std::uint32_t data[62];
};
```

## Fonts_Z

```cpp
struct Fonts_Z // 4
{
    std::uint32_t friendlyNameCRC32;
};
```

```cpp
struct Fonts_Z_Data
{
    std::uint32_t characterCount;
    struct Character
    {
        std::uint32_t id;
            // Maybe ascii or unicode
        std::uint32_t materialIndex;
            // Index in the materialCRC32s table of the material with this character
        float point;
        float height;
        float y;
        float x;
        float width;
    } characters[characterCount];
    std::uint32_t materialCRC32Count;
    std::uint32_t materialCRC32s[materialCRC32Count];
};
```

## GameObj_Z

```cpp
struct GameObj_Z // 4
{
    std::uint32_t friendlyNameCRC32;
        // CRC32 hash of some name
};
```

```cpp
struct GameObj_Z // > 4
{
    std::uint32_t friendlyNameCRC32;
        // CRC32 hash of some name
    std::uint32_t crc32Count;
    std::uint32_t crc32s[crc32Count];
};
```

```cpp
struct GameObj_Z_Data
{
    std::uint32_t childCount;
        // Number of children
    struct Child
    {
        std::uint32_t strLen;
            // Size of the string contents of the child
        char str[strLen];
            // String contents of the child
            // NULL terminated
        std::uint32_t inWorld;
            // bool 0/1
            // 0 when the str is PIPO or empty or other values
            // 1 when its a vehicle name or something
            // maybe related to when the object is physical?
        std::uint32_t crc32Count;
        std::uint32_t crc32s[crc32Count];
    } children[childCount];
};
```

## GenWorld_Z

```cpp
struct GenWorld_Z // 98
{
    std::uint32_t nameCRC32;
    std::uint32_t u0;
    float floats[21];
    std::uint32_t u1;
    std::uint16_t u2;
};
```

## GwRoad_Z

```cpp
struct GwRoad_Z // 4
{
    std::uint32_t u0;
};
```

```cpp
struct GwRoad_Z_Data
{
    std::uint8_t data[];
};
```

## LightData_Z

```cpp
struct LightData_Z // 4
{
    std::uint32_t crc32;
};
```

```cpp
struct LightData_Z // 8
{
    std::uint32_t crc32;
    std::uint32_t zero;
};
```

```cpp
struct LightData_Z_Data
{
    std::uint32_t count;
    float normalX;
    float normalY;
    float normalZ;
    float point0X;
    float point0Y;
    float point0Z;
    std::uint32_t zero0;
    std::uint32_t zero1;
    std::uint32_t zero2;
    std::uint32_t unknownSize;
    float point1X;
    float point2Y;
    float point3Z;
};
```

## Lod_Z

```cpp
struct Lod_Z // 98
{
    std::uint32_t nameCRC32;
    std::uint32_t lodDataCRC32;
    float floats[21];
    std::uint32_t u1;
    std::uint16_t u2;
};
```

```cpp
struct Lod_Z // > 98
{
    std::uint32_t nameCRC32;
    std::uint32_t crc32Count;
    std::uint32_t crc32s[crc32Count];
    float floats[21];
    std::uint32_t u1;
    std::uint16_t u2;
};
```

```cpp
struct Lod_Z_Data
{
    std::uint32_t unknown0Count;
    struct Unknown0
    {
        float a;
        float b;
        float c;
        float d;
        std::uint32_t e;
        float f;
    } unknown0s[unknown0Count];
    std::uint32_t unknown1Count;
    struct Unknown1
    {
        float a;
        float b;
        float c;
        float d;
        float e;
        float f;
        float g;
        float h;
        float i;
        float j;
        float k;
        float l;
        float m;
        float n;
        float o;
        float p;
        std::uint32_t q;
        float r;
    };
    std::uint32_t unknown2Count;
    std::uint32_t unknown3Count;
    float u0;
    std::uint32_t skinCRC32Count;
    std::uint32_t skinCRC32s[skinCRC32Count];
    std::uint32_t u1;
    std::uint32_t u3;
    std::uint32_t unknown2Count;
    struct Unknown2
    {
        std::uint32_t soundEntryCount;
        struct SoundEntry
        {
            std::uint32_t id;
            std::uint32_t soundCRC32;
        } soundEntries[soundEntryCount];
    } unknown2s[unknown2Count];
    std::uint32_t zero;
};
```

## LodData_Z

```cpp
struct LodData_Z// 4
{
    std::uint32_t nameCRC32;
        // CRC32 hash of the name
};
```

```cpp
struct LodData_Z_Data
{
    std::uint8_t unknownByte0;
    std::uint8_t unknownByte1;
    std::uint8_t zeroByte0;
    std::uint8_t zeroByte0;
    std::uint32_t crc32Count;
    std::uint32_t crc32s[crc32Count];
    std::uint32_t zero0;
    std::uint8_t hasMore;
    if (hasMore)
    {
        std::uint8_t padding[24];
            // 0xFF
        std::uint32_t u1;
        std::uint32_t zero1;
        std::uint32_t u2;
        std::uint32_t zero2;
        std::uint32_t zero3;
        std::uint32_t zero4;
        float scaleX;
        float scaleY;
        float scaleZ;
        std::uint32_t zero5;
        std::uint32_t zero6;
        std::uint32_t zero7;
        std::uint32_t u6;
        std::uint32_t zero8;
        std::uint32_t zero9;
        std::uint32_t zero10;
        std::uint32_t zero11;
    }
};
```

## Material_Z

https://docs.microsoft.com/en-us/windows/win32/api/d3d9helper/nf-d3d9helper-idirect3ddevice9-setvertexshaderconstantf

```cpp
struct Material_Z // 4
{
    std::uint32_t friendlyNameCRC32;
};
```

```cpp
struct Material_Z // > 4
{
    std::uint32_t friendlyNameCRC32;
    std::uint32_t crc32Count;
    std::uint32_t crc32s[crc32Count];
};
```

```cpp
struct Material_Z_Data
{
    float vertexShaderConstantFs[34];
        // Theres some uint32s in here so I'll need to see which data goes to which calls
    std::uint32_t diffuseBitmapCRC32;
    std::uint32_t unknownBitmapCRC320;
    std::uint32_t metalBitmapCRC32;
    std::uint32_t unknownBitmapCRC321;
    std::uint32_t greyBitmapCRC32;
    std::uint32_t normalBitmapCRC32;
    std::uint32_t dirtBitmapCRC32;
    std::uint32_t unknownBitmapCRC322;
    std::uint32_t unknownBitmapCRC323;
    // The following fields are only present in the > 4 format
    std::uint8_t unknown0;
    std::uint32_t bitmapCRC32s[crc32Count];
        // Do not match the crc32s in the header
        // May be 0
};
```

## MaterialAnim_Z

```cpp
struct MaterialAnim_Z // 4
{
    std::uint32_t friendlyNameCRC32;
};
```

```cpp
struct MaterialAnim_Z_Data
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
    std::uint32_t materialCRC32;
    std::uint32_t unknown15;
    std::uint8_t unknown16;
};
```

## MaterialObj_Z

```cpp
struct MaterialObj_Z // 4
{
    std::uint32_t gameObjNameCRC32;
};
```

```cpp
struct MaterialObj_Z_Data
{
    std::uint32_t entryCount;
    struct Entry
    {
        std::uint32_t arrayNameCRC32;
            // MaterialAnim_Zs are accessed by index
        std::uint32_t materialAnimCRC32sCount;
        std::uint32_t materialAnimCRC32s[materialAnimCRC32sCount];
    } entries[entryCount];
};
```

## Mesh_Z

```cpp
struct Mesh_Z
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
struct Mesh_Z_Data
{
    std::uint8_t padding[24];
    std::uint32_t materialCRC32Count;
    std::uint32_t materialCRC32s[materialCRC32Count];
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
    };
    std::uint32_t unknown4Count;
    struct Unknown4
    {
        std::uint16_t u0;
        std::uint32_t u1;
    } unknown4s[unknown4Count];
};
```

## MeshData_Z

```cpp
struct MeshData_Z // 4
{
    std::uint32_t friendlyNameCRC32;
};
```

```cpp
struct MeshData_Z // 8
{
    std::uint32_t friendlyNameCRC32;
    std::uint32_t zero;
};
```

```cpp
struct MeshData_Z_Data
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

## Node_Z

```cpp
struct Node_Z // 4
{
    std::uint32_t friendlyNameCRC32;
};
```

```cpp
struct Node_Z // > 4
{
    std::uint32_t friendlyNameCRC32;
    std::uint32_t crc32Count;
    std::uint32_t crc32s[crc32Count];
};
```

```cpp
struct Node_Z_Data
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
    float unknown10[24];
    std::int16_t unknown11[17];
    float unknown12[16];
    // The following fields are only in the >4 variety
    std::uint8_t data[390];
};
```

## Omni_Z

Omni Light

```cpp
struct Omni_Z // 98
{
    std::uint32_t nameCRC32;
    std::uint32_t u0;
    float floats[21];
    std::uint32_t u1;
    std::uint16_t u2;
};
```

```cpp
struct Omni_Z_Data
{
    std::uint32_t data[48];
    std::uint32_t materialAnimCRC32;
    std::uint32_t zero;
};
```

## Particles_Z



## ParticlesData_Z

```cpp
struct ParticlesData_Z // 4
{
    std::uint32_t unknownNodeCRC32;
};
```

```cpp
struct ParticlesData_Z_Data
{
    std::uint32_t equals257;
        // Always 257
    float positionX;
    float positionY;
    float positionZ;
    float velocityX;
    float velocityY;
    float velocityZ;
    std::uint32_t shortCount;
    std::uint16_t short[shortCount];
    std::uint32_t zero;
        // Always 0
};
```

## RotShape_Z

```cpp
struct RotShape_Z // 98
{
    std::uint32_t nameCRC32;
    std::uint32_t rotShapeDataCRC32;
    float floats[21];
    std::uint32_t u1;
    std::uint16_t u2;
};
```

```cpp
struct RotShape_Z_Data
{
    std::uint32_t vector0Count;
    struct Vector0
    {
        float x;
        float y;
        float z;
    } vector0s[vector0Count];
    std::uint32_t u1;
    std::uint32_t intCount;
    std::uint32_t ints[intCount];
    std::uint32_t vector1Count;
    struct Vector1
    {
        float x;
        float y;
        float z;
    } vector1s[vector1Count];
    std::uint32_t pairCount;
    struct Pair
    {
        float x;
        float y;
    } pairs[pairCount];
    std::uint32_t materialCRC32Count;
    std::uint32_t materialCRC32s[materialCRC32Count];
    float s;
    std::uint16_t u5;
};
```

## RotShapeData_Z

```cpp
struct RotShapeData_Z // 4
{
    std::uint32_t unknownNodeCRC32;
};
```

```cpp
struct RotShapeData_Z_Data
{
    std::uint32_t one;
        // Always 1
    std::uint32_t shortCount;
    std::uint16_t shorts[shortCount];
    std::uint8_t padding[shortCount * 28];
        // 0xFF
};
```

## Rtc_Z

```cpp
struct Rtc_Z // 4
{
    std::uint32_t unknownCRC32;
        // Some crc32
};
```

```cpp
struct Rtc_Z // 8
{
    std::uint32_t unknownCRC32;
        // Some crc32
    std::uint32_t zero;
        // Always 0
};
```

```cpp
struct Rtc_Z_Data
{
    float u0;
    std::uint32_t u1;
    std::uint32_t unknownNodeCRC32;
    std::uint32_t u2;
    std::uint32_t u3;
    std::uint32_t u4;
    // ...
};
```

## Skel_Z

```cpp
struct Skel_Z_Data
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
        float mat[4][4];
        std::uint32_t unk;
        std::uint32_t parent;
        std::uint8_t data[36];
    } bones[boneCount];
    std::uint32_t materialCRC32Count;
    std::uint32_t materialCRC32s[materialCRC32Count];
    std::uint32_t meshDataCRC32Count;
    std::uint32_t meshDataCRC32s[meshDataCRC32Count];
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

## Skin_Z

```cpp
struct Skin_Z_Data
{
    std::uint32_t meshCRC32Count;
    std::uint32_t meshCRC32s[meshCRC32Count];
    std::uint32_t u0;
    std::uint32_t u1;
    std::uint32_t u2;
    std::uint32_t u3;
    float u4;
    std::uint32_t u5;
    std::uint32_t unknown0Count;
    struct Unknown0
    {
        std::uint32_t unknown1Count;
        struct Unknown1
        {
            std::uint32_t data[25];
        } unknown1s[unknown1Count];
    } unknown0s[unknown0Count];
};
```

## Sound_Z

```cpp
struct Sound_Z // 8
{
    std::uint32_t crc32;
    std::uint32_t zero;
};
```

```cpp
struct Sound_Z // 14
{
    std::uint32_t crc32;
    std::uint32_t sampleRate;
    std::uint32_t dataSize;
        // Size of the data
    std::uint32_t soundType;
        // Values used in FUEL:
        //   * 1
        //   * 3
        //   * 5
        //   * 7
};
```

```cpp
struct Sound_Z_Data
{
    std::uint8_t data[dataSize];
        // Raw signed 16-bit PCM, little-endian, 1 channel audio data
};
```

## Spline_Z

```cpp
struct Spline_Z // 98
{
    std::uint32_t nameCRC32;
    std::uint32_t zero;
    float floats[21];
    std::uint32_t u1;
    std::uint16_t u2;
};
```

```cpp
struct Spline_Z_Data
{
    std::uint32_t unknown0Count;
    struct Unknown0
    {
        float x;
        float y;
        float z;
    } unknown0s[unknown0Count];
    std::uint32_t unknown1Count;
    struct Unknown1
    {
        std::uint8_t data[240];
    } unknown1s[unknown1Count];
    float unknown2;
    float unknown3;
    float unknown4;
    float unknown5;
    float unknown6;
};
```

## SplineGraph_Z

```cpp
struct SplineGraph_Z // 98
{
    std::uint32_t nameCRC32;
    std::uint32_t zero;
    float floats[21];
    std::uint32_t u1;
    std::uint16_t u2;
};
```

```cpp
struct SplineGraph_Z_Data
{
    std::uint32_t unknown0Count;
    struct Unknown0
    {
        float x;
        float y;
        float z;
    } unknown0s[unknown0Count];
    std::uint32_t unknown1Count;
    struct Unknown1
    {
        std::uint8_t data[240];
    } unknown1s[unknown1Count];
    float unknown2;
    float unknown3;
    float unknown4;
    float unknown5;
    float unknown6;
    std::uint32_t unknown7Count;
    std::uint32_t unknown7s[unknown7Count];
    std::uint32_t unknown8Count;
    struct Unknown8
    {
        // ...
    } unknown8s[unknown8Count];
    std::uint32_t unknown9Count;
    struct Unknown9
    {
        // ...
    } unknown9s[unknown9Count];
};
```

## Surface_Z

```cpp
struct Surface_Z_Data
{
    std::uint32_t unknown0Count;
    struct Unknown0
    {
        float x;
        float y;
        float z;
    } unknown0s[unknown0Count];
    std::uint32_t unknown1Count;
    struct Unknown1
    {
        float w;
        float x;
        float y;
        float z;
    } unknown1s[unknown1Count];
    std::uint32_t unknown2Count;
    std::uint32_t unknown3Count;
    // ...
};
```

## SurfaceDatas_Z

```cpp
struct SurfaceDatas_Z // 4
{
    std::uint32_t friendlyNameCRC32;
};
```

```cpp
struct SurfaceDatas_Z_Data
{
    std::uint32_t one;
        // Always 1
};
```

## UserDefine_Z

```cpp
struct UserDefine_Z // 4
{
    std::uint32_t nameCRC32;
        // CRC32 hash of some name
        // Not the same as the crc32
};
```

```cpp
struct UserDefine_Z // 8
{
    std::uint32_t nameCRC32;
        // CRC32 hash of some name
        // Not the same as the crc32
    std::uint32_t zero;
        // Always 0
};
```

```cpp
struct UserDefine_Z_Data
{
    std::uint32_t strLen;
        // Size of the string contents of the UserDefine_Z
    char str[strLen];
        // String contents of the UserDefine_Z
        // Not NULL terminated
};
```

## Warp_Z

```cpp
struct Warp_Z // 4
{
    std::uint32_t friendlyNameCRC32;
};
```

```cpp
struct Warp_Z_Data
{
    std::uint32_t u0;
    float u0;
        // -50
    float u1;
        // -50
    float u2;
        // 50
    float u3;
        // -50
    float u4;
        // -50
    float u5;
        // -50
    float u6;
        // 50
    float u7;
        // -50
    float u8;
        // -50
    float u9;
        // 50
    float u10;
        // -50
    float u11;
        // 50
    float u12;
        // -50
    float u13;
        // 50
    float u14;
        // 50
    float u15;
        // -50
    float u16;
        // 50
    float u17;
        // -50
    float u18;
        // 50
    float u19;
        // 50
    float u20;
        // -50
    float u21;
        // 50
    float u22;
        // 50
    float u23;
        // 50
    float u24;
        // 1
    float u25;
        // 0
    float u26;
        // 50
    float u27;
    float u28;
    float u29;
    float u30;
    float u31;
    float u32;
    float u33;
        // 0
    float u34;
        // 0
};
```

## World_Z


```cpp
struct World_Z // 4
{
    std::uint32_t u0;
};
```

```cpp
struct World_Z_Data
{
    std::uint8_t data[];
        // Theres some tables and a lot of padding
        // I have no use for World_Z objects so I'm not looking further
};
```

## WorldRef_Z


