## Animation_Z



## Binary_Z

```cpp
struct Binary_Z // 4
{
    std::uint32_t unknownCRC32;
};
```

```cpp
struct Binary_Z_Data
{
    std::uint8_t data[];
};
```

## Bitmap_Z



## Camera_Z



## CollisionVol_Z



## Fonts_Z



## GameObj_Z

```cpp
struct GameObj_Z // 4
{
    std::uint32_t nameCRC32;
        // CRC32 hash of some name
};
```

```cpp
struct GameObj_Z // > 4
{
    std::uint32_t nameCRC32;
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
        std::uint32_t u0;
        std::uint32_t crc32Count;
        std::uint32_t crc32s[crc32Count];
    } children[childCount];
};
```

## GenWorld_Z



## GwRoad_Z



## LightData_Z



## Lod_Z



## LodData_Z



## Material_Z



## MaterialAnim_Z



## MaterialObj_Z



## Mesh_Z



## MeshData_Z



## Node_Z



## Omni_Z



## Particles_Z



## ParticlesData_Z



## RotShape_Z



## RotShapeData_Z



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
    // No idea
};
```

## Skel_Z



## Skin_Z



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
        //   * 4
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



## SplineGraph_Z



## Surface_Z



## SurfaceDatas_Z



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



## World_Z



## WorldRef_Z


