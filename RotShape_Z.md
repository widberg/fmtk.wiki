[Chum World ROTSHAPE](https://github.com/Jellonator/chum-world/wiki/ROTSHAPE)  
[ImFUEL RotShape_Z](https://github.com/widberg/ImFUEL/blob/master/patterns/RotShape_Z.hexpat)

```cpp
struct RotShape_Z : Object_Z {
    PascalArray<Vec3f> verticies;
        // verticies.size = ints.size
    float u1;
        // Always 0?
    PascalArray<std::uint32_t> ints;
        // ints.size = verticies.size
        // Always full of 0s?
    PascalArray<Vec3f> sizes;
        // sizes.size = 2 * ints.size
    PascalArray<Vec2f> texcoords;
        // texcoords.size = 2 * sizes.size
    PascalArray<crc32_t> materialCRC32s;
        // Typically only 1
    float scale;
    std::uint16_t billboardMode;
};
```

## RotShapeData_Z

[ImFUEL RotShapeData_Z](https://github.com/widberg/ImFUEL/blob/master/patterns/RotShapeData_Z.hexpat)

```cpp
struct RotShapeData_Z : ResourceObject_Z {
    std::uint32_t one;
        // Always 1
    PascalArray<std::uint16_t> shorts;
    std::uint8_t padding[shorts.size * 28];
        // 0xFF
};
```
