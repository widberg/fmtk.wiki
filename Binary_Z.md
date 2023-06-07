[Chum World TXT](https://github.com/Jellonator/chum-world/wiki/TXT)  
[ImFUEL Binary_Z](https://github.com/widberg/ImFUEL/blob/master/patterns/Binary_Z.hexpat)

```cpp
struct Binary_Z : ResourceObject_Z {
    PascalArray<std::uint8_t> data;
};
```

The internal representation of the data follows this struct. These store float lookup tables that map `x` and `z` coordinates to a `y` coordinate. This is used for a low-resolution height map and defining terrain types. There is a program to decode these files into images in the [fuel-map](https://github.com/widberg/fuel-map/) repository's [heightmap directory](https://github.com/widberg/fuel-map/tree/master/heightmap). There are pre-decoded images in the [binary_maps directory](https://github.com/widberg/fuel-map/tree/master/docs/binary_maps).

```cpp
struct Internal {
    std::uint32_t width;
    std::uint32_t height;
        // width == height
    float two;
        // 2
    std::int32_t negative_one;
        // -1
    float denominator;
    std::uint32_t limit;
    std::uint32_t float_data_size;
    std::uint32_t float_data[float_data_size-1];
    std::uint32_t lookup[width * width / 16];
};
```
