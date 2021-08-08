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
    float color[4];
    float emission[3];
    int32 unknown0;
    float params[2];
    int32 unknown1;
    int32 unknown2;
    int32 unknown3;
    float unknown4;
    int32 unknown5;
    int32 unknown6;
    float specular[3];
    int32 unknown7;
    float unknownvec[3];
    int32 unknown8;
    int32 unknown9;
    int32 unknown10;
    float unknown11;
    int32 unknown12;
    float unknown13;
    int32 unknown14;
    float falloff[2];
    int32 unknown15;
    int32 unknown16;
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
