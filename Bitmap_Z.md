[Chum World BITMAP](https://github.com/Jellonator/chum-world/wiki/BITMAP)  
[ImZouna Bitmap_Z](https://github.com/widberg/ImZouna/blob/master/patterns/fuel/Bitmap_Z.hexpat)

Additional reading https://docs.microsoft.com/en-us/windows/win32/direct3ddds/dds-header

```cpp
struct Bitmap_Z_Header : ResourceObject_Z { // 32
    std::uint16_t multipleImages;
        // 0 for one image
        // 2 for 6 image cubemap
        // Always 0 except for 1 image in SHARED where it's 2
        // used as a loop count
        // 0, 1, 2
        // 2 - 6
        // !2 - 1
        // only 0 and 2 dont lead to a fail return
    std::uint32_t width;
    std::uint32_t height;
    std::uint32_t dataSize;
    std::uint8_t renderFlags;
        // 0, 53, 60, 181
        // Flag masks:
        //   * 0x80 unused
        //   * 0x20 unused
        //   * 0x10 unused
        //   * 0x8 unused
        //   * 0x4 something
        //   * 0x1 unused
        // If u1 & 0x4 == 0, then some bools are set in the renderer
    std::uint8_t bitmapType;
        // Unused?
        // Whether a bitmap is a diffuse, normal, specular, etc...
    std::uint16_t zero;
        // Padding?
        // Always 0
    float layer;
        // lower is higher layer
        // > 0 doesnt get drawn
        // so transparent textures show up on top
        // gets added to something in the renderer
        // usually 0
        // sometimes -1 or -2
        // x + y + u7
        // result of addition is often -1.0
    std::uint8_t inputDXTVersion;
        // Unused?
        // 14 - DXT1
        // 16 - DXT5
        // 0 - multiple input files
        // always matchs dxtVersion1 except for the cube map
    std::uint8_t mipMapCount;
    std::uint8_t four;
        // Unused?
        // Always 4
    std::uint8_t inputUnused3;
        // Unused?
        // 3 - normal
        // 0 - multiple input images
        // Always 3 except for the SHARED cubmap where it is 0
    std::uint8_t pixelFormat;
        // See the table
        // used as a loop count
    std::uint8_t rdrRelated;
        // material related
        // 0, 1, 2
        // If 1 material RdrFlag is ORed with 0x40
        // If 2 material RdrFlag is ORed with 0x20
        // Else nothing
        // material RdrFlag Masked with 0x1f
        // 0xFF for the cube map texture
};
```

<details>
  <summary>010 Editor Binary Template</summary>

```cpp
//------------------------------------------------
//--- 010 Editor v11.0.1 Binary Template
//------------------------------------------------

struct Bitmap_Z_Header
{
    uint32 friendly_name_crc32;
    uint16 dwCaps2;
    uint32 width;
    uint32 height;
    uint32 dataSize;
    ubyte u1;
    ubyte bitmapType;
    uint16 zero;
    float u7;
    ubyte dxtVersion0;
    ubyte mipMapCount;
    ubyte u2;
    ubyte u3;
    ubyte dxtVersion1;
    ubyte u4;
} bitmap;
```

</details>

## `pixelFormat`

| `pixelFormat` | type | bytes per pixel |
| --- | --- | --- |
| 0<sup>†</sup> | BM_NONE | 0.0 |
| 1<sup>†</sup> | BM_4 | 0.5 |
| 2<sup>†</sup> | BM_8 | 1.0 |
| 3<sup>†</sup> | | 0.0 |
| 4<sup>†</sup> | | 0.0 |
| 5<sup>†</sup> | | 0.0 |
| 6<sup>†</sup> | | 0.0 |
| 7 | BM_5551 | 2.0 |
| 8 | BM_565 | 2.0 |
| 9<sup>†</sup> | | 0.0 |
| 10 | BM_4444 | 2.0 |
| 11<sup>†</sup> | BM_1555 | 2.0 |
| 12 | BM_8888 | 4.0 |
| 13 | BM_888 | 3.0 |
| 14 | BM_DXT1 | 0.5 |
| 15 | BM_DXT3 | 1.0 |
| 16 | BM_DXT5 | 1.0 |
| 17 | BM_DXT5n | 1.0 |
| 18<sup>†</sup> | BM_CTX1 | 0.5 |
| 19<sup>†</sup> | BM_R16F | 2.0 |
| 20 | BM_R32F | 4.0 |
| 21<sup>†</sup> | BM_R16G16F | 4.0 |
| 22<sup>†</sup> | BM_R32G32F | 8.0 |
| 23 | BM_R16G16B16A16F | 8.0 |
| 24 | BM_R32G32B32A32F | 16.0 |
| 25<sup>†</sup> | BM_D24X8 | 4.0 |
| 26 | BM_I8 | 1.0 |
| 27<sup>†</sup> | BM_U12 | 1.5 |
| 28<sup>†</sup> | BM_U16 | 2.0 |
| 29<sup>†</sup> | BM_U16_CP0 | 2.0 |
| 30 | BM_JPEG_FILE | 0.0 |

<sup>†</sup> Not handled by the game

The [`D3DXCreateTextureFromFileInMemory`](https://learn.microsoft.com/en-us/windows/win32/direct3d9/d3dxcreatetexturefromfileinmemory) function is used for `BM_JPEG_FILE`.

## Alternate Formats

Formats used in older BigFiles

```cpp
struct Bitmap_Z {
    std::uint8_t data[__header.dataSize];
        // DXT1 or DXT5 compressed image data based on dxtVersion0
};
```

Alternate format:

```cpp
struct Bitmap_Z_Header_Alt // 13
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
struct Bitmap_Z_Alt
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
