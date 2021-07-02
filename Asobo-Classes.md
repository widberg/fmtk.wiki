# Information

The same warning about accuracy from the [Asobo DPC File Format Specification](https://github.com/widberg/fmtk/wiki/Asobo-DPC-File-Format-Specification) entry applies to this page. I recommend reading that entry first.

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

template<class T>
struct PascalArray
{
    std::uint32_t size;
    T data[size];
};

struct PascalString
{
    std::uint32_t size;
    char string[size];
};

struct PascalStringNULL
{
    std::uint32_t size;
    char string[size - 1];
};

using crc32_t = std::uint32_t;
    // Same as a DWORD with the semantic distinction that the value must be a valid object path hash or 0
```

# Headers

More data may exist after these definitions but it is not read by the game in the general header deserialization functions. It is either unread or read by the classes individually.

## `ResourceObject_Z : BaseObject_Z`

```cpp
struct ResourceObject_Z : BaseObject_Z // 4
{
    crc32_t friendlyNameCRC32;
};
```

```cpp
struct ResourceObject_Z : BaseObject_Z // > 4
{
    crc32_t friendlyNameCRC32;
    PascalArray<crc32_t> crc32s;
};
```

## `Object_Z : ResourceObject_Z`

[Chum World TransformationHeader](https://github.com/Jellonator/chum-world/wiki#transformation-header)

```cpp
struct Object_Z // 98
{
    crc32_t friendlyNameCRC32;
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

```cpp
struct Object_Z // > 98
{
    crc32_t friendlyNameCRC32;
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

| Class Name | Structure | Complete | dpc fmt |
|------------|-----------|----------|---------|
| [Animation_Z](https://github.com/widberg/fmtk/wiki/Animation_Z) | ✅ |  |  |
| [Binary_Z](https://github.com/widberg/fmtk/wiki/Binary_Z) | ✅ | ✅ | ✅ |
| [Bitmap_Z](https://github.com/widberg/fmtk/wiki/Bitmap_Z) | ✅ |  | ✅ |
| [Camera_Z](https://github.com/widberg/fmtk/wiki/Camera_Z) | ✅ | ✅ | ✅ |
| [CollisionVol_Z](https://github.com/widberg/fmtk/wiki/CollisionVol_Z) | ✅ | ✅ |  |
| [Fonts_Z](https://github.com/widberg/fmtk/wiki/Fonts_Z) | ✅ | ✅ | ✅ |
| [GameObj_Z](https://github.com/widberg/fmtk/wiki/GameObj_Z) | ✅ | ✅ | ✅ |
| [GenWorld_Z](https://github.com/widberg/fmtk/wiki/GenWorld_Z) | ✅ |  |  |
| [GwRoad_Z](https://github.com/widberg/fmtk/wiki/GwRoad_Z) | ✅ |  |  |
| [LightData_Z](https://github.com/widberg/fmtk/wiki/LightData_Z) | ✅ | ✅ |  |
| [Lod_Z](https://github.com/widberg/fmtk/wiki/Lod_Z) | ✅ |  |  |
| [LodData_Z](https://github.com/widberg/fmtk/wiki/Lod_Z) | ✅ |  |  |
| [Material_Z](https://github.com/widberg/fmtk/wiki/Material_Z) | ✅ |  | ✅ |
| [MaterialAnim_Z](https://github.com/widberg/fmtk/wiki/MaterialAnim_Z) | ✅ |  | ✅ |
| [MaterialObj_Z](https://github.com/widberg/fmtk/wiki/MaterialObj_Z) | ✅ | ✅ | ✅ |
| [Mesh_Z](https://github.com/widberg/fmtk/wiki/Mesh_Z) | ✅ |  |  |
| [MeshData_Z](https://github.com/widberg/fmtk/wiki/Mesh_Z) | ✅ | ✅ | ✅ |
| [Node_Z](https://github.com/widberg/fmtk/wiki/Node_Z) | ✅ |  |  |
| [Omni_Z](https://github.com/widberg/fmtk/wiki/Omni_Z) | ✅ |  |  |
| [Particles_Z](https://github.com/widberg/fmtk/wiki/Particles_Z) | ✅ |  |  |
| [ParticlesData_Z](https://github.com/widberg/fmtk/wiki/Particles_Z) | ✅ | ✅ | ✅ |
| [RotShape_Z](https://github.com/widberg/fmtk/wiki/RotShape_Z) | ✅ | ✅ |  |
| [RotShapeData_Z](https://github.com/widberg/fmtk/wiki/RotShape_Z) | ✅ | ✅ | ✅ |
| [Rtc_Z](https://github.com/widberg/fmtk/wiki/Rtc_Z) | ✅ |  |  |
| [Skel_Z](https://github.com/widberg/fmtk/wiki/Skel_Z) | ✅ |  |  |
| [Skin_Z](https://github.com/widberg/fmtk/wiki/Skin_Z) | ✅ |  |  |
| [Sound_Z](https://github.com/widberg/fmtk/wiki/Sound_Z) | ✅ | ✅ | ✅ |
| [Spline_Z](https://github.com/widberg/fmtk/wiki/Spline_Z) | ✅ | ✅ |  |
| [SplineGraph_Z](https://github.com/widberg/fmtk/wiki/SplineGraph_Z) | ✅ |  |  |
| [Surface_Z](https://github.com/widberg/fmtk/wiki/Surface_Z) | ✅ |  |  |
| [SurfaceDatas_Z](https://github.com/widberg/fmtk/wiki/Surface_Z) | ✅ | ✅ | ✅ |
| [UserDefine_Z](https://github.com/widberg/fmtk/wiki/UserDefine_Z) | ✅ | ✅ | ✅ |
| [Warp_Z](https://github.com/widberg/fmtk/wiki/Warp_Z) | ✅ | ✅ | ✅ |
| [World_Z](https://github.com/widberg/fmtk/wiki/World_Z) | ✅ |  |  |
| [WorldRef_Z](https://github.com/widberg/fmtk/wiki/WorldRef_Z) | ✅ |  |  |
