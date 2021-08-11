[Chum World MATERIAL](https://github.com/Jellonator/chum-world/wiki/MATERIAL)

https://docs.microsoft.com/en-us/windows/win32/api/d3d9helper/nf-d3d9helper-idirect3ddevice9-setvertexshaderconstantf

```cpp
struct Material_Z : ResourceObject_Z // 172
{
    Vec4f color;
        // rgba
    Vec3f emission;
    std::int32_t unknown0;
    float vertexShaderConstantFs[26];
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
};
```

```cpp
//------------------------------------------------
//--- 010 Editor v11.0.1 Binary Template
//------------------------------------------------

struct Material_Z
{
    float constants0;
    float constants1;
    float constants2;
    float constants3;
    float constants4;
    float constants5;
    float constants6;
    int32 unknown0;
    float t00;
    float t01;
    int32 unknown1;
    int32 something;
    float t10;
    float t11;
    int32 enabledBitmaps;
    int32 RdrFlag;
    float t20;
    float t21;
    float tMatrixEnd;
    float someAngle;
    float unknownvecX;
    float unknownvecY;
    float unknownvecZ;
    float unknown80;
    float unknown81;
    float unknown82;
    float unknown83;
    float unknown84;
    float tRX;
    float tRY;
    float tRZ;
    float tRW;
    int32 moreFlags;
    int32 moreMoreFlags;
    uint32 diffuseBitmapCRC32;
    uint32 unknownBitmapCRC320;
    uint32 metalBitmapCRC32;
    uint32 unknownBitmapCRC321;
    uint32 greyBitmapCRC32;
    uint32 normalBitmapCRC32;
    uint32 dirtBitmapCRC32;
    uint32 unknownBitmapCRC322;
    uint32 unknownBitmapCRC323;
} material;
```

```cpp
struct Material_Z : ResourceObject_Z // 177
{
    Vec4f color;
        // rgba
    Vec3f emission;
    std::int32_t unknown0;
    float vertexShaderConstantFs[31];
        // Theres some uint32s in here so I'll need to see which data goes to which calls
    std::uint8_t opt;
    if (opt != 0)
    {
        crc32_t unknownCRC32s[2];
    }
    std::uint32_t bitmapCRC32s[6];
};
```

```cpp
struct Material_Z : ResourceObject_Z // 181
{
    Vec4f color;
        // rgba
    Vec3f emission;
    std::int32_t unknown0;
    float vertexShaderConstantFs[34];
        // Theres some uint32s in here so I'll need to see which data goes to which calls
    std::uint8_t opt;
    if (opt != 0)
    {
        crc32_t unknownCRC32s[2];
    }
    std::uint32_t bitmapCRC32s[6];
};
```
