[Chum World ROTSHAPE](https://github.com/Jellonator/chum-world/wiki/ROTSHAPE)  
[ImFUEL RotShape_Z](https://github.com/widberg/ImFUEL/blob/master/patterns/RotShape_Z.hexpat)

```cpp
struct RotShape_Z : Object_Z {
    PascalArray<Vec3f> origins;
        // origins.size = material_indices.size
        // center of each rotshape
    float zero;
        // Always 0?
    PascalArray<std::uint32_t> material_indices;
        // material_indices.size = origins.size
        // Always full of 0s?
        // materials index of each rotshape
    PascalArray<Vec3f> sizes;
        // sizes.size = 2 * origins.size
        // sizes of each rotshape
    PascalArray<Vec2f> texcoords;
        // texcoords.size = 4 * origins.size
        // texcoords of corners of each rotshape
    PascalArray<crc32_t> materialCRC32s;
        // Typically only 1
    float scale;
    std::uint16_t billboardMode;
        // 0 - Y-axis
        // 1 - All axis
};
```
