# Information

The same warning about accuracy from the [Asobo DPC File Format Specification](https://github.com/widberg/fmtk/wiki/Asobo-DPC-File-Format-Specification) entry applies to this page. I recommend reading that entry first. The class specifications are regarding the serialized format found in BigFiles **NOT** the C++ object structure.

# Older Versions

While there are some noticeable differences, [the Chum World wiki](https://github.com/Jellonator/chum-world/wiki) and [zouna-templates-docs](https://github.com/CMebaS/zouna-templates-docs/blob/master/templates/rat/World_Z.bt) are incredibly useful. A number of the file formats are exactly the same and the remaining ones only require minor modifications in most cases.

# Shared Structure Definitions

In addition to the usual [Asobo File Format Idioms](https://github.com/widberg/fmtk/wiki/Asobo-File-Format-Idioms), the following structures are shared by some of the object formats.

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

struct Vec3i32
{
    std::int32_t x;
    std::int32_t z;
    std::int32_t y;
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
```

```cpp
struct KeyframerFloatComp_Z
{
    std::uint16_t flags;
    std::uint32_t count;
    struct
    {
        float time;
        std::uint16_t a;
        std::uint16_t b;
        std::uint16_t c;
        std::uint16_t d;
    } data[count];
};

struct KeyframerFloatLinearComp_Z
{
    std::uint16_t flags;
    std::uint32_t count;
    struct
    {
        float time;
        float data;
    } data[count];
};

struct KeyframerFloat_Z
{
    std::uint16_t flags;
    std::uint32_t count;
    struct
    {
        float time;
        float a;
        float b;
        float c;
     } data[count];
};

struct KeyframerVec2fLinear_Z
{
    std::uint16_t flags;
    std::uint32_t count;
    struct
    {
        float time;
        Vec2f data;
    } data[count];
};

struct KeyframerVec2fLinearComp_Z
{
    std::uint16_t flags;
    std::uint32_t count;
    struct
    {
        float time;
        std::uint16_t a;
        std::uint16_t b;
    } data[count];
};

struct KeyframerVec3fComp_Z
{
    std::uint16_t flags;
    std::uint32_t count;
    struct
    {
        float time;
        std::uint16_t a;
        std::uint16_t b;
        std::uint16_t c;
        std::uint16_t d;
        std::uint16_t e;
        std::uint16_t f;
        std::uint16_t g;
        std::uint16_t h;
        std::uint16_t i;
        std::uint16_t j;
    } data[count];
};

struct KeyframerVec3fLinear_Z
{
    std::uint16_t flags;
    std::uint32_t count;
    struct
    {
        float time;
        Vec3f data;
    } data[count];
};

struct KeyframerExtVec3f_Z
{
    std::uint16_t flags;
    std::uint32_t count;
    struct
    {
        std::uint16_t time;
        std::uint16_t flags;
            // 0x80
        float a;
        float b;
        float c;
        float d;
        float e;
        float f;
        float g;
        float h;
        float i;
    } data[count];
};

struct KeyframerVec4fLinearComp_Z
{
    std::uint16_t flags;
    std::uint32_t count;
    struct
    {
        float time;
        Vec4f data;
    } data[count];
};

struct KeyframerVec4fLinear_Z
{
    std::uint16_t flags;
    std::uint32_t count;
    struct
    {
        float time;
        Vec4f data;
    } data[count];
};

struct KeyframerHdl_Z // KeyframerHandle
{
    std::uint32_t count;
    struct
    {
        float time;
        crc32_t crc32;
    } data[count];
};

struct KeyframerFlag_Z
{
    std::uint32_t count;
    struct
    {
        float time;
        std::uint32_t flag;
    } data[count];
};

struct KeyframerRot_Z
{
    std::uint32_t count;
    struct
    {
        float time;
        std::uint16_t a;
        std::uint16_t b;
        std::uint16_t c;
        std::uint16_t d;
    } data[count];
};

struct KeyframerBezierRot_Z
{
    std::uint32_t count;
    struct
    {
        float time;
        std::uint16_t a;
        std::uint16_t b;
        std::uint16_t c;
        std::uint16_t d;
        std::uint16_t e;
        std::uint16_t f;
        std::uint16_t g;
        std::uint16_t h;
        std::uint16_t i;
        std::uint16_t j;
        std::uint16_t k;
        std::uint16_t l;
        std::uint16_t m;
        std::uint16_t n;
        std::uint16_t o;
        std::uint16_t p;
        std::uint16_t q;
        std::uint16_t r;
    } data[count];
};

struct KeyframerMessage_Z
{
    std::uint32_t count;
    struct
    {
        float time;
        std::uint32_t count;
        struct
        {
            std::uint32_t name0;
            std::uint32_t name1;
            std::uint32_t name2;
            std::uint32_t name3;
            std::uint32_t name4;
        } data[count];
    } data[count];
};
```

```cpp
struct Sphere_Z
{
    Vec3f center;
    float radius;
};
```

# Headers

## `ResourceObject_Z : BaseObject_Z`

```cpp
struct ResourceObject_Z : BaseObject_Z // 4
{
    crc32_t linkCRC32;
};
```

```cpp
struct ResourceObject_Z : BaseObject_Z // > 4
{
    crc32_t linkCRC32;
    PascalArray<crc32_t> crc32s;
};
```

## `Object_Z : ResourceObject_Z`

[Chum World TransformationHeader](https://github.com/Jellonator/chum-world/wiki#transformation-header)  
[zouna-templates-docs rat/GameObj_Z](https://github.com/CMebaS/zouna-templates-docs/blob/master/templates/rat/GameObj_Z.bt)

```cpp
struct Object_Z // 98
{
    crc32_t linkCRC32;
    crc32_t dataCRC32;
        // The associated data object for this object or 0 if there is none
    Quat rot;
    Mat4f transform;
    float radius;
        // radius of the object
        // meshes use this in the close calculations
        //   if 0 then the object will never pop out
        //   how close the camera is allowed to get to the object before it pops out
        // particles also use this
    std::uint32_t flags;
        // 0x2 - mesh load additional field
        // 0x4 - set in a mesh but never checked
    std::uint16_t type;
        // Possible values:
        //   * 6 - Mesh_Z
        //   * 12
        //   * 13
        //   * 16
        //   * 26
};
```

```cpp
struct Object_Z // > 98
{
    crc32_t linkCRC32;
    PascalArray<crc32_t> crc32s;
    crc32_t dataCRC32;
        // The associated data object for this object or 0 if there is none
    Quat rot;
    Mat4f transform;
    float unknown2;
        // 0, 99.99999
    float unknown0;
    std::uint16_t unknown1;
};
```

# Classes

| Class Name | Status |
|------------|-----------|
| [Animation_Z](https://github.com/widberg/fmtk/wiki/Animation_Z) | Solvedish |
| [Binary_Z](https://github.com/widberg/fmtk/wiki/Binary_Z) | **Solved**✔️ |
| [Bitmap_Z](https://github.com/widberg/fmtk/wiki/Bitmap_Z) | **Solved**✔️ |
| [Camera_Z](https://github.com/widberg/fmtk/wiki/Camera_Z) | **Solved**✔️ |
| [CollisionVol_Z](https://github.com/widberg/fmtk/wiki/CollisionVol_Z) | **Solved**✔️ |
| [Fonts_Z](https://github.com/widberg/fmtk/wiki/Fonts_Z) | **Solved**✔️ |
| [GameObj_Z](https://github.com/widberg/fmtk/wiki/GameObj_Z) | **Solved**✔️ |
| [GenWorld_Z](https://github.com/widberg/fmtk/wiki/GenWorld_Z) | Solvedish |
| [GwRoad_Z](https://github.com/widberg/fmtk/wiki/GwRoad_Z) | **Solved**✔️ |
| [LightData_Z](https://github.com/widberg/fmtk/wiki/LightData_Z) | **Solved**✔️ |
| [Lod_Z](https://github.com/widberg/fmtk/wiki/Lod_Z) | **Solved**✔️ |
| [LodData_Z](https://github.com/widberg/fmtk/wiki/Lod_Z#loddata_z) | **Solved**✔️ |
| [Material_Z](https://github.com/widberg/fmtk/wiki/Material_Z) | Solvedish |
| [MaterialAnim_Z](https://github.com/widberg/fmtk/wiki/MaterialAnim_Z) | Solvedish |
| [MaterialObj_Z](https://github.com/widberg/fmtk/wiki/MaterialObj_Z) | **Solved**✔️ |
| [Mesh_Z](https://github.com/widberg/fmtk/wiki/Mesh_Z) | **Solved**✔️ |
| [MeshData_Z](https://github.com/widberg/fmtk/wiki/Mesh_Z) | **Solved**✔️ |
| [Node_Z](https://github.com/widberg/fmtk/wiki/Node_Z) | **Solved**✔️ |
| [Omni_Z](https://github.com/widberg/fmtk/wiki/Omni_Z) | **Solved**✔️ |
| [Particles_Z](https://github.com/widberg/fmtk/wiki/Particles_Z) | Solvedish |
| [ParticlesData_Z](https://github.com/widberg/fmtk/wiki/Particles_Z#ParticlesData_Z) | **Solved**✔️ |
| [RotShape_Z](https://github.com/widberg/fmtk/wiki/RotShape_Z) | **Solved**✔️ |
| [RotShapeData_Z](https://github.com/widberg/fmtk/wiki/RotShape_Z) | **Solved**✔️ |
| [Rtc_Z](https://github.com/widberg/fmtk/wiki/Rtc_Z) | Solvedish |
| [Skel_Z](https://github.com/widberg/fmtk/wiki/Skel_Z) | **Solved**✔️ |
| [Skin_Z](https://github.com/widberg/fmtk/wiki/Skin_Z) | **Solved**✔️ |
| [Sound_Z](https://github.com/widberg/fmtk/wiki/Sound_Z) | **Solved**✔️ |
| [Spline_Z](https://github.com/widberg/fmtk/wiki/Spline_Z) | **Solved**✔️ |
| [SplineGraph_Z](https://github.com/widberg/fmtk/wiki/SplineGraph_Z) | Structured |
| [Surface_Z](https://github.com/widberg/fmtk/wiki/Surface_Z) | Solvedish |
| [SurfaceDatas_Z](https://github.com/widberg/fmtk/wiki/Surface_Z) | **Solved**✔️ |
| [UserDefine_Z](https://github.com/widberg/fmtk/wiki/UserDefine_Z) | **Solved**✔️ |
| [Warp_Z](https://github.com/widberg/fmtk/wiki/Warp_Z) | **Solved**✔️ |
| [World_Z](https://github.com/widberg/fmtk/wiki/World_Z) | Solvedish |
| [WorldRef_Z](https://github.com/widberg/fmtk/wiki/WorldRef_Z) | **Solved**✔️ |

Status meanings:

* Structured: The format can be read and written to but the field names and purposes are mostly unknown.
* Solvedish: The format can be read and written to and the field names and purposes are mostly known.
* **Solved**✔️: The format can be read and written to and the field names and purposes are all known.