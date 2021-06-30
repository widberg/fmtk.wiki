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
