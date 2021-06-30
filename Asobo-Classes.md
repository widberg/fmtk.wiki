# Information

The same warning about accuracy from the [Asobo DPC File Format Specification](https://github.com/widberg/fmtk/wiki/Asobo-DPC-File-Format-Specification) entry applies to this page. I recommend reading that entry first.

| Class Name | Structure | Complete | dpc fmt |
|------------|-----------|----------|---------|
| [Anim_Z](#Anim_Z) | ✅ |  |  |
| [Binary_Z](#Binary_Z) | ✅ | ✅ | ✅ |
| [Bitmap_Z](#Bitmap_Z) | ✅ |  | ✅ |
| [Camera_Z](#Camera_Z) | ✅ | ✅ | ✅ |
| [CollisionVol_Z](#CollisionVol_Z) | ✅ | ✅ |  |
| [Font_Z](#Font_Z) | ✅ | ✅ | ✅ |
| [GameObj_Z](#GameObj_Z) | ✅ | ✅ | ✅ |
| [GenWorld_Z](#GenWorld_Z) | ✅ |  |  |
| [GwRoad_Z](#GwRoad_Z) | ✅ |  |  |
| [LightData_Z](#LightData_Z) | ✅ | ✅ |  |
| [Lod_Z](#Lod_Z) | ✅ |  |  |
| [LodData_Z](#LodData_Z) | ✅ |  |  |
| [Material_Z](#Material_Z) | ✅ |  | ✅ |
| [MaterialAnim_Z](#MaterialAnim_Z) | ✅ |  | ✅ |
| [MaterialObj_Z](#MaterialObj_Z) | ✅ | ✅ | ✅ |
| [Mesh_Z](#Mesh_Z) | ✅ |  |  |
| [MeshData_Z](#MeshData_Z) | ✅ | ✅ | ✅ |
| [Node_Z](#Node_Z) | ✅ |  |  |
| [Omni_Z](#Omni_Z) | ✅ |  |  |
| [Particles_Z](#Particles_Z) | ✅ |  |  |
| [ParticlesData_Z](#ParticlesData_Z) | ✅ | ✅ | ✅ |
| [RotShape_Z](#RotShape_Z) | ✅ | ✅ |  |
| [RotShapeData_Z](#RotShapeData_Z) | ✅ | ✅ | ✅ |
| [Rtc_Z](#Rtc_Z) | ✅ |  |  |
| [Skel_Z](#Skel_Z) | ✅ |  |  |
| [Skin_Z](#Skin_Z) | ✅ |  |  |
| [Sound_Z](#Sound_Z) | ✅ | ✅ | ✅ |
| [Spline_Z](#Spline_Z) | ✅ | ✅ | ✅ |
| [SplineGraph_Z](#SplineGraph_Z) | ✅ |  |  |
| [Surface_Z](#Surface_Z) | ✅ |  |  |
| [SurfaceDatas_Z](#SurfaceDatas_Z) | ✅ | ✅ | ✅ |
| [UserDefine_Z](#UserDefine_Z) | ✅ | ✅ | ✅ |
| [Warp_Z](#Warp_Z) | ✅ | ✅ | ✅ |
| [World_Z](#World_Z) | ✅ |  |  |
| [WorldRef_Z](#WorldRef_Z) | ✅ |  |  |

# Older Versions

While there are some noticeable differences, [the Chum World wiki](https://github.com/Jellonator/chum-world/wiki) is incredibly useful. A number of the file formats are exactly the same and the remaining ones only require minor modifications in most cases. Anyone writing this off as useless is making a huge mistake; that wiki is a goldmine.

# Shared Structure Definitions

```cpp
struct Vec2f
{
    float x;
    float z;
};

struct Vec3f
{
    float x;
    float z;
    float y;
};

struct Vec4f
{
    float x;
    float z;
    float y;
    float w;
};

struct Vec3u32
{
    std::uint32_t x;
    std::uint32_t z;
    std::uint32_t y;
};

struct Quat
{
    float i;
    float j;
    float k;
    float w;
};

struct Mat3f
{
    float data[3][3];
        // left to right top to bottom. Row major.
};

struct Mat4f
{
    float data[4][4];
        // left to right top to bottom. Row major.
};

template<class T>
struct PascalArray
{
    std::uint32_t size;
    T data[size];
};

using crc32_t = std::uint32_t;
```

# Headers

More data may exist after these definitions but it is not read by the game in the general header deserialization functions. It is either unread or read by the classes individually.

## `ResourceObject_Z : BaseObject_Z`

```cpp
struct ResourceObject_Z : BaseObject_Z // 4
{
    std::uint32_t friendlyNameCRC32;
};
```

```cpp
struct ResourceObject_Z : BaseObject_Z // > 4
{
    std::uint32_t friendlyNameCRC32;
    std::uint32_t crc32Count;
    std::uint32_t crc32s[crc32Count];
};
```

## `Object_Z : ResourceObject_Z`

[Chum World TransformationHeader](https://github.com/Jellonator/chum-world/wiki#transformation-header)

```cpp
struct Object_Z // 98
{
    std::uint32_t nameCRC32;
    std::uint32_t crc32orZero;
    Mat4f transform;
    std::uint8_t floats[26];
};
```

```cpp
struct Object_Z // > 98
{
    std::uint32_t nameCRC32;
    std::uint32_t crc32Count;
    std::uint32_t crc32s[crc32Count];
    std::uint8_t floats[90];
};
```

# Classes

## Anim_Z

```cpp
struct Anim_Z : ResourceObject_Z
{
    float a;
    float b;
    std::uint16_t c;
    std::uint16_t d;
    PascalArray<Vec3f> vectors;
    std::uint32_t unknown0Count;
    struct Unknown0
    {
        std::uint8_t data[10][4];
    } unknown0s[unknown0Count];
    std::uint16_t unknown2flag;
    std::uint32_t unknown2Count;
    struct Unknown2
    {
       struct Unknown
       {
           std::uint32_t unknown0;
           std::uint32_t unknown1;
       } unknowns[3];
    } unknown2s[unknown2Count];
    std::uint16_t unknown3flag;
    PascalArray<Unknown2> unknown3s;
    std::uint32_t unknown4Count;
    struct Unknown4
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
    } unknown4s[unknown4Count];
    std::uint16_t unknown5flag;
    std::uint32_t unknown5Count;
    struct Unknown5
    {
       std::uint32_t unknown0;
       std::uint32_t unknown1;
       std::uint32_t unknown2;
    } unknown5s[unknown5Count];
    std::uint16_t unknown6flag;
    PascalArray<Unknown5> unknown6s;
    std::uint16_t unknown7flag;
    PascalArray<Unknown2> unknown7s;
    std::uint16_t unknown8flag;
    PascalArray<Unknown2> unknown8s;
    std::uint16_t unknown9flag;
    PascalArray<Unknown5> unknown9s;
    std::uint16_t unknown10flag;
    PascalArray<Unknown5> unknown10s;
    std::uint16_t unknown11flag;
    PascalArray<Unknown5> unknown11s;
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
    struct Unknown15
    {
       std::uint32_t unknown0;
       std::uint32_t unknown1;
       std::uint32_t unknown2;
    } unknown14s[unknown15Count];
};
```

## Binary_Z

[Chum World TXT](https://github.com/Jellonator/chum-world/wiki/TXT)

```cpp
struct Binary_Z : ResourceObject_Z
{
    std::uint32_t size;
    std::uint8_t data[size];
};
```

## Bitmap_Z

[Chum World BITMAP](https://github.com/Jellonator/chum-world/wiki/BITMAP)

Additional reading https://docs.microsoft.com/en-us/windows/win32/direct3ddds/dds-header

```cpp
struct Bitmap_Z // 32
{
    std::uint32_t friendly_name_crc32;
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
        // 14 - DXT1
        // 16 - DXT5
    std::uint8_t mipMapCount;
    std::uint8_t u2;
        // Always 4
    std::uint8_t u3;
        // Always 3 except for the SHARED cubmap where it is 0
    std::uint8_t dxtVersion1;
        // 14 - DXT1
        // 16 - DXT5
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
        // DXT1 or DXT5 compressed image data based on dxtVersion0
};
```

Alternate format:

```cpp
struct Bitmap_Z // 13
{
    std::uint32_t friendly_name_crc32;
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
    std::uint32_t width;
    std::uint32_t height;
    std::uint32_t zero;
    std::uint32_t unknown0;
        // 60
    std::uint16_t unknown1;
        // 7
    std::uint8_t unknown2;
        // 4
    std::uint8_t data[data_size - 19];
        // DXT1 or DXT5 compressed image data based on dxtVersion0
};
```

## Camera_Z

[Chum World CAMERA](https://github.com/Jellonator/chum-world/wiki/CAMERA)

```cpp
struct Camera_Z : Object_Z
{
    float angleOfView;
        // radians
        // always 0.8726646
    float zero;
        // Near plane?
    std::uint32_t nodeCRC32;
};
```

## CollisionVol_Z

[Chum World COLLISIONVOL](https://github.com/Jellonator/chum-world/wiki/COLLISIONVOL)

```cpp
struct CollisionVol_Z : Object_Z
{
    std::uint32_t unknown0;
    Mat4f localTransform;
    Mat4f localTransformInverse;
    std::uint32_t zeros[28];
    crc32_t volumeType;
    std::uint32_t unknown1;
};
```

## Font_Z

```cpp
struct Font_Z : ResourceObject_Z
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

[Chum World GAMEOBJ](https://github.com/Jellonator/chum-world/wiki/GAMEOBJ)

```cpp
struct GameObj_Z : ResourceObject_Z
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
struct GenWorld_Z : Object_Z
{
    std::uint32_t unknown0;
    std::uint32_t unknown1;
    std::uint32_t unknown2;
    PascalArray<std::uint32_t> unknown3s;
    PascalArray<std::uint32_t> unknown4s;
    PascalArray<std::uint32_t> unknown5s;
    std::uint32_t unknown6;
    std::uint32_t unknown7Count;
    struct Unknown7
    {
        std::uint32_t unknown0Count;
        std::uint8_t unknown0s[unknown0Count];
        PascalArray<std::uint32_t> unknown1s;
    } unknown7s[unknown7Count];
    std::uint32_t unknown8Count;
    struct Unknown8
    {
        std::uint32_t unknown0;
        std::uint8_t data[127];
    } unknown8s[unknown8Count];
    std::uint32_t unknown9Count;
    struct Unknown9
    {
        std::uint8_t data[64];
    } unknown9s[unknown9Count];
    std::uint32_t unknown10Count;
    struct Unknown10
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1s[8];
        std::uint32_t unknown2;
        std::uint32_t unknown3;
        std::uint32_t unknown4;
    } unknown10s[unknown10Count];
    std::uint32_t unknown11Count;
    struct Unknown11
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1;
    } unknown11s[unknown11Count];
    std::uint32_t unknown12Count;
    struct Unknown12
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1;
    } unknown12s[unknown12Count];
    std::uint32_t unknown13Count;
    struct Unknown13
    {
        std::uint32_t unknown0s[8];
        PascalArray<std::uint32_t> unknown1;
    } unknown13s[unknown13Count];
};
```

## GwRoad_Z

```cpp
struct GwRoad_Z : ResourceObject_Z
{
    // thiscall 007DAAF0
    // thiscall 008145A0
    // thiscall 006CFEA0
    // end thiscall
    std::uint32_t unknown0Count;
    std::uint32_t unknown1;
    std::uint32_t unknown2;
    std::uint32_t unknown3;
    std::uint32_t unknown4;
    struct Unknown0
    {
        std::uint8_t flag;
            // 0x80 seams to do something
        std::uint32_t unknown0Count;
        struct Unknown0
        {
            std::uint8_t unknown0;
            std::uint8_t unknown1;
            std::uint8_t unknown2;
            std::uint8_t unknown3;
            std::uint8_t unknown4;
        } unknown0s[unknown0Count];
    } unknown0s[unknown0Count];
    std::uint32_t unknown5Count;
    std::uint32_t unknown6;
    std::uint32_t unknown7;
    std::uint32_t unknown8;
    std::uint32_t unknown9;
    struct Unknown5
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1;
        std::uint32_t unknown2;
        std::uint32_t unknown3;
        std::uint32_t unknown4;
        std::uint32_t unknown5;
        std::uint32_t unknown6;
        std::uint32_t unknown7;
        std::uint32_t unknown8s[unknown0 & 0xFFFF];
    } unknown5s[unknown5Count];
    std::uint32_t unknown6;
};
```

## LightData_Z

[Chum World LIGHT](https://github.com/Jellonator/chum-world/wiki/LIGHT)

```cpp
struct LightData_Z : ResourceObject_Z
{
    std::uint32_t unknown0;
        // 0/1
    Vec3f color;
        // normalized rgb
    Vec3f unknown1;
        // not normalized
    Vec3u32 unknown2;
        // (-1, -1, -1)/(0, 0, 0)
    std::uint32_t unknownFlag;
        // 0x00200000 if unknown0 = 0
        // 0x00400000 if unknown0 = 1
    Vec3f unknown3;
        // not normalized
};
```

## Lod_Z

[Chum World LOD](https://github.com/Jellonator/chum-world/wiki/LOD)

```cpp
struct Lod_Z : Object_Z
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
struct LodData_Z : ResourceObject_Z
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

[Chum World MATERIAL](https://github.com/Jellonator/chum-world/wiki/MATERIAL)

https://docs.microsoft.com/en-us/windows/win32/api/d3d9helper/nf-d3d9helper-idirect3ddevice9-setvertexshaderconstantf

```cpp
struct Material_Z : ResourceObject_Z
{
    Vec4f color;
        // rgba
    Vec3f emission;
    float vertexShaderConstantFs[20];
        // Theres some uint32s in here so I'll need to see which data goes to which calls
    Mat3f transform;
    Vec2f translate;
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

[Chum World MATERIALANIM](https://github.com/Jellonator/chum-world/wiki/MATERIALANIM)

```cpp
struct MaterialAnim_Z : ResourceObject_Z
{
    std::uint32_t unknown0Count;
    struct MaterialAnimZUnknown0
    {
        float unknown0;
        float unknown1;
    } unknown0s[unknown0Count];
    std::uint16_t unknown2flag;
    std::uint32_t unknown2Count;
    struct MaterialAnimZUnknown23
    {
        float unknown0;
        float unknown1;
        float unknown2;
    } unknown2s[unknown2Count];
    std::uint16_t unknown3flag;
    std::uint32_t unknown3Count;
    MaterialAnimZUnknown23 unknown3s[unknown3Count];
    std::uint16_t colors4flag;
    std::uint32_t colors4Count;
    struct Color
    {
        float unknown0;
        std::uin32_t rgba;
    } colors4s[colors4Count];
    std::uint16_t unknown5flag;
    std::uint32_t unknown5Count;
    struct MaterialAnimZUnknown56
    {
        float unknown0;
        float unknown1;
        float unknown2;
        float unknown3;
    } unknown5s[unknown5Count];
    std::uint16_t unknown6flag;
    std::uint32_t unknown6Count;
    MaterialAnimZUnknown56 unknown6s[unknown6Count];
    std::uint16_t colors7flag;
    std::uint32_t colors7Count;
    Color colors7s[colors7Count];
    std::uint16_t unknown8flag;
    std::uint32_t unknown8Count;
    struct MaterialAnimZUnknown89
    {
        float unknown0;
        float unknown1;
        float unknown2;
        float unknown3;
        float unknown4;
    } unknown8s[unknown8Count];
    std::uint16_t unknown9flag;
    std::uint32_t unknown9Count;
    MaterialAnimZUnknown89 unknown9s[unknown9Count];
    std::uint16_t unknown10flag;
    std::uint32_t unknown10Count;
    struct MaterialAnimZUnknown1011
    {
        float unknown0;
        float unknown1;
        float unknown2;
        float unknown3;
        float unknown4;
    } unknown10s[unknown10Count];
    std::uint16_t unknown11flag;
    std::uint32_t unknown11Count;
    MaterialAnimZUnknown1011 unknown11s[unknown11Count];
    std::uint32_t materialCRC32;
    float unknown_float;
    std::uint8_t unknown15;
};
```

## MaterialObj_Z

[Chum World MATERIALOBJ](https://github.com/Jellonator/chum-world/wiki/MATERIALOBJ)

```cpp
struct MaterialObj_Z : ResourceObject_Z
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

## MeshData_Z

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

## Node_Z

[Chum World NODE](https://github.com/Jellonator/chum-world/wiki/NODE)

```cpp
struct Node_Z : ResourceObject_Z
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

[Chum World OMNI](https://github.com/Jellonator/chum-world/wiki/OMNI)

Omni Light

```cpp
struct Omni_Z : Object_Z
{
    std::uint32_t data[48];
    std::uint32_t materialAnimCRC32;
    std::uint32_t zero;
};
```

## Particles_Z

```cpp
struct Particles_Z : Object_Z
{
    std::uint32_t unknown0Count;
    struct Unknown0
    {
         std::uint32_t data[19];
         std::uint16_t unknown1flag;
         std::uint32_t unknown1Count;
         struct Unknown1
         {
             std::uint32_t unknown0;
             std::uint32_t unknown1;
             std::uint32_t unknown2;
         } unknown1s[unknown1Count];
         std::uint16_t unknown2flag;
         std::uint32_t unknown2Count;
         struct Unknown2
         {
             std::uint32_t unknown0;
             std::uint32_t unknown1;
             std::uint32_t unknown2;
             std::uint32_t unknown3;
             std::uint32_t unknown4;
         } unknown2s[unknown2Count];
         std::uint16_t unknown3flag;
         PascalArray<Unknown2> unknown3s;
         std::uint16_t unknown4flag;
         std::uint32_t unknown4Count;
         struct Unknown4
         {
             std::uint32_t unknown0;
             std::uint32_t unknown1;
         } unknown4s[unknown4Count];
         std::uint16_t unknown5flag;
         std::uint32_t unknown5Count;
         struct Unknown5
         {
             std::uint32_t unknown0;
             std::uint32_t unknown1;
             std::uint32_t unknown2;
             std::uint32_t unknown3;
         } unknown5s[unknown5Count];
         std::uint16_t unknown6flag;
         PascalArray<Unknown5> unknown6s;
         std::uint16_t unknown7flag;
         PascalArray<Unknown4> unknown7s;
         std::uint32_t unknown8;
    } unknown0s[unknown0Count];
    std::uint32_t unknown1Count;
    struct Unknown1
    {
        std::uint8_t data[64];
    } unknown1s[unknown1Count];
    std::uint32_t unknown2;
    std::uint16_t unknown3;
};
```

## ParticlesData_Z

```cpp
struct ParticlesData_Z : ResourceObject_Z
{
    std::uint32_t equals257;
        // Always 257
    float positionX;
    float positionY;
    float positionZ;
    float velocityX;
    float velocityY;
    float velocityZ;
    std::uint32_t shortsCount;
    std::uint16_t shorts[shortsCount];
    std::uint32_t zero;
        // Always 0
};
```

## RotShape_Z

[Chum World ROTSHAPE](https://github.com/Jellonator/chum-world/wiki/ROTSHAPE)

```cpp
struct RotShape_Z : Object_Z
{
    PascalArray<Vec3f> verticies;
    float u1;
    PascalArray<std::uint32_t> ints;
    PascalArray<Vec3f> sizes;
    PascalArray<Vec2f> texcoords;
    PascalArray<crc32_t> materialCRC32s;
    float scale;
    std::uint16_t billboardMode;
};
```

## RotShapeData_Z

```cpp
struct RotShapeData_Z : ResourceObject_Z
{
    std::uint32_t one;
        // Always 1
    PascalArray<std::uint16_t> shorts;
    std::uint8_t padding[shorts.size * 28];
        // 0xFF
};
```

## Rtc_Z

```cpp
struct Rtc_Z : ResourceObject_Z
{
    float unknown0;
    std::uint32_t unknown1Count;
    struct Unknown1
    {
        std::uint32_t unknownNodeCRC32;
        std::uint16_t unknown1;
        std::uint32_t unknown2Count;
        struct Unknown2
        {
            std::uint16_t unknown0;
            std::uint16_t unknown1;
            std::uint16_t unknown2;
        } unknown2s[unknown2Count];
        std::uint16_t unknown3flag;
        std::uint32_t unknown3Count;
        struct Unknown3
        {
            struct Unknown
            {
                std::uint16_t unknown0;
                std::uint16_t unknown1;
            } unknowns[5];
        } unknown3s[unknown3Count];
        std::uint16_t unknown4flag;
        std::uint32_t unknown4Count;
        struct Unknown4
        {
            struct Unknown
            {
                std::uint16_t unknown0;
                std::uint16_t unknown1;
            } unknowns[5];
        } unknown4s[unknown4Count];
        std::uint32_t unknown5Count;
        struct Unknown5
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
        } unknown5s[unknown5Count];
    } unknown1s[unknown1Count];
    std::uint32_t unknown2Count;
    struct Unknown2
    {
        std::uint32_t unknown0;
        std::uint16_t unknown1;
        std::uint16_t unknown2flag;
        std::uint32_t unknown2Count;
        struct Unknown2
        {
           std::uint32_t unknown0;
           std::uint32_t unknown1;
           std::uint32_t unknown2;
        } unknown2s[unknown2Count];
        std::uint16_t unknown3flag;
        PascalArray<Unknown2> unknown3s;
        std::uint16_t unknown4flag;
        std::uint32_t unknown4Count;
        struct Unknown4
        {
           std::uint32_t unknown0;
           std::uint32_t unknown1;
           std::uint32_t unknown2;
           std::uint32_t unknown3;
        } unknown4s[unknown4Count];
        std::uint16_t unknown5flag;
        PascalArray<Unknown2> unknown5s;
    } unknown2s[unknown2Count];
    PascalArray<std::uint32_t> unknown3s;
    std::uint32_t unknown4Count;
    struct Unknown4
    {
        std::uint32_t unknown0;
        std::uint16_t unknown1;
    } unknown4s[unknown4Count];
    std::uint16_t unknown5flag;
    std::uint32_t unknown5Count;
    struct Unknown5
    {
       struct Unknown
       {
           std::uint32_t unknown0;
           std::uint32_t unknown1;
       } unknowns[3];
    } unknown5s[unknown5Count];
    std::uint16_t unknown6flag;
    std::uint32_t unknown6Count;
    struct Unknown6
    {
       std::uint32_t unknown0;
       std::uint32_t unknown1;
       std::uint32_t unknown2;
    } unknown6s[unknown6Count];
    std::uint16_t unknown7flag;
    PascalArray<Unknown6> unknown7s;
    std::uint32_t unknown8Count;
    struct Unknown8
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1;
        std::uint32_t unknown2;
        std::uint32_t unknown3;
        std::uint8_t unknown4;
        std::uint32_t unknown5;
        std::uint32_t unknown6;
    } unknown8s[unknown8Count];
    std::uint32_t unknown9Count;
    struct Unknown9
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1;
        std::uint32_t unknown2;
        std::uint32_t unknown3;
        std::uint32_t unknown4;
        std::uint32_t unknown5;
    } unknown9s[unknown9Count];
    PascalArray<std::uint32_t> unknown10s;
    PascalArray<std::uint32_t> unknown11s;
    std::uint32_t unknown12Count;
    struct Unknown12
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
    } unknown12s[unknown12Count];
};
```

## Skel_Z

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

## Skin_Z

[Chum World SKIN](https://github.com/Jellonator/chum-world/wiki/SKIN)

```cpp
struct Skin_Z : Object_Z
{
    PascalArray<crc32_t> meshCRC32s;
    std::uint32_t u0;
    std::uint32_t u1;
    std::uint32_t u2;
    std::uint32_t u3;
    float oneAndAHalf;
    std::uint32_t dataCount;
    std::uint32_t skinSectionCount;
    struct SkinSection
    {
        std::uint32_t skinSubsectionCount;
        struct SkinSubsection
        {
            crc32_t vertexGroupCRC32;
            crc32_t unknownCRC320;
            crc32_t unknownCRC321;
            crc32_t unknownCRC322;
            std::uint32_t data[dataCount];
        } skinSubsections[skinSubsectionCount];
    } skinSections[skinSectionCount];
};
```

## Sound_Z

[Chum World SOUND](https://github.com/Jellonator/chum-world/wiki/SOUND)

```cpp
struct Sound_Z_Header : ResourceObject_Z
{
    std::uint32_t crc32;
    std::uint32_t sampleRate;
// the following fields only exist if sample rate > 0
    std::uint32_t dataSize;
        // Size of the data
    std::uint16_t soundType;
        // Values used in FUEL:
        //   * 1
        //   * 3
        //   * 5
        //   * 7
// optional
    std::uint16_t zero;
};
```

```cpp
struct Sound_Z
{
    std::uint8_t data[dataSize];
        // Raw signed 16-bit PCM, little-endian, 1 channel audio data
};
```

## Spline_Z

[Chum World SPLINE](https://github.com/Jellonator/chum-world/wiki/SPLINE)

```cpp
struct Spline_Z : Object_Z
{
    PascalArray<Vec3f> vertices;
    std::uint32_t splineSectionCount;
    struct SplineSection
    {
        std::uint16_t p1;
        std::uint16_t p2;
        std::uint16_t p1_t;
        std::uint16_t p2_t;
        std::uint32_t unknown0;
        float length;
        struct SplineSubsection
        {
            Vec3f point1;
            Vec3f point2;
            float length;
        } subsections[8];
    } unknown1s[splineSectionCount];
    float unknown0[4];
    float length;
};
```

## SplineGraph_Z

```cpp
struct SplineGraph_Z : Object_Z
{
    PascalArray<Vec3f> unknown0s;
    std::uint32_t unknown1Count;
    struct Unknown1
    {
        std::uint8_t data[60][4];
    } unknown1s[unknown1Count];
    float unknown2;
    float unknown3;
    float unknown4;
    float unknown5;
    float unknown6;
    PascalArray<std::uint32_t> unknown7s;
    std::uint32_t unknown8Count;
    struct Unknown8
    {
         std::uint32_t unknown0size;
         std::uint8_t data[unknown0size];
    } unknown8s[unknown8Count];
    std::uint32_t unknown9Count;
    struct Unknown9
    {
         std::uint32_t unknown0size;
         std::uint8_t data[unknown0size];
    } unknown9s[unknown9Count];
};
```

## Surface_Z

[Chum World SURFACE](https://github.com/Jellonator/chum-world/wiki/SURFACE)

```cpp
struct Surface_Z : Object_Z
{
    PascalArray<Vec3f> vertices;
    std::uint32_t unknown1Count;
    struct Unknown1
    {
        float w;
        float x;
        float y;
        float z;
    } unknown1s[unknown1Count];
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
            std::uint32_t data[43];
        } unknown5;
        std::uint32_t unknown6;
    } unknown4s[unknown4Count];
    std::uint32_t unknown7Count;
    struct Unknown7
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1;
    } unknown7s[unknown7Count];
    std::uint32_t unknown8Count;
    struct Unknown8
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1;
        std::uint32_t unknown2;
    } unknown8s[unknown8Count];
    std::uint32_t unknown9Count;
    struct Unknown9
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1;
        std::uint32_t unknown2;
    } unknown9s[unknown9Count];
    std::uint32_t unknown10Count;
    struct Unknown10
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1;
    } unknown10s[unknown10Count];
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

## SurfaceDatas_Z

```cpp
struct SurfaceDatas_Z : ResourceObject_Z
{
    std::uint32_t one;
        // Always 1
};
```

## UserDefine_Z

[Chum World USERDEFINE](https://github.com/Jellonator/chum-world/wiki/USERDEFINE)

```cpp
struct UserDefine_Z : ResourceObject_Z
{
    std::uint32_t strLen;
        // Size of the string contents of the UserDefine_Z
    char str[strLen];
        // String contents of the UserDefine_Z
        // Not NULL terminated
};
```

## Warp_Z

[Chum World WARP](https://github.com/Jellonator/chum-world/wiki/WARP)

Skybox

```cpp
struct Warp_Z : ResourceObject_Z
{
    std::uint32_t materialCRC32;
    struct Vector
    {
        float x;
        float z;
        float y;
    } vertices[8];
    float u24;
        // 1
    float u25;
        // 0
    float radius;
        // 50
    Vec2f texcoords[4];
};
```

## World_Z

[Chum World WORLD](https://github.com/Jellonator/chum-world/wiki/WORLD)

```cpp
struct World_Z : ResourceObject_Z
{
    // thiscall 007AAD40
    std::uint32_t unknown11;
    std::uint32_t unknown12;
    std::uint32_t unknown13;
    std::uint32_t unknown14;
    std::uint32_t unknown15;
    std::uint32_t unknown16;
    PascallArray<std::uint32_t>unknown17s;
    std::uint32_t unknownSize;
    std::uint8_t unknowns[unknownSize];
    std::uint32_t unknown0Count;
    struct Unknown0
    {
        std::uint8_t data[64];
    } unknown0s[unknown0Count];
    // thiscall 00643740
    std::uint32_t unknown0s[16];
    PascalArray<std::uint32_t> unknown1s;
    std::uint32_t unknow2Count;
    struct Unknown2
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1;
        std::uint32_t unknown2;
        std::uint32_t unknown3;
        std::uint32_t unknown4;
        std::uint32_t unknown5;
    } unknown2s[unknow2Count];
    // thiscall 00643740
    std::uint32_t unknown3s[16];
    PascalArray<std::uint32_t> unknown4s;
    PascalArray<Unknown2> unknown5s;
    // end thiscalls
    PascalArray<std::uint32_t> unknown6s;
    PascalArray<std::uint32_t> unknown7s;
    PascalArray<std::uint32_t> unknown8s;
    PascalArray<std::uint32_t> unknown9s;
    PascalArray<std::uint32_t> unknown10s;
    PascalArray<std::uint32_t> unknown11s;
    PascalArray<std::uint32_t> unknown12s;
};
```

## WorldRef_Z

```cpp
struct WorldRef_Z : Object_Z
{
    // thiscall 7AAD40
    std::uint32_t unknown11;
    std::uint32_t unknown12;
    std::uint32_t unknown13;
    std::uint32_t unknown14;
    std::uint32_t unknown15;
    std::uint32_t unknown16;
    PascallArray<std::uint32_t>unknown17s;
    std::uint32_t unknownSize;
    std::uint8_t unknowns[unknownSize];
    std::uint32_t unknown0Count;
    struct Unknown0
    {
        std::uint8_t data[64];
    } unknown0s[unknown0Count];
    // end thiscalls
    std::uint32_t unknown1;
    std::uint32_t unknown2;
    std::uint32_t unknown3;
    std::uint32_t unknown4;
    std::uint32_t unknown5;
    std::uint32_t unknown6;
    std::uint32_t unknown7Count;
    struct Unknown7
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1;
    } unknown7s[unknown7Count];
    std::uint32_t unknown8Size;
    std::uint8_t unknown8s[unknown8Size];
    PascalArray<std::uint32_t> unknown9s;
};
```
