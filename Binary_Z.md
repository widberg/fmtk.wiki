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

```cpp
#define CHUNK_SIZE (4)

struct LookupDescription {
    std::uint16_t horizon : 12;
    std::uint32_t altitudes_index : 20;
};

struct AltitudePack {
    std::uint8_t odd : 4;
    std::uint8_t even : 4;
};

// height at (x, y) is horizon + altitude
// the horizon is the lowest height in a chunk
// altitude is the distance above the horizon
// if the maximum height in a chunk is < 2^4 more than the horizon, a packed altitude is used
// otherwise, unpacked altidute is used
// packed altitudes have 16 bits of height and unpacked have 20
// so the maximum height is (2^20)-1
float lookup_float(std::uint32_t x, std::uint32_t y, std::uint32_t lookup_desc_width,
                  std::uint32_t packed_altitudes_size, void* altitudes,
                  LookupDescription *lookup) {
  LookupDescription lookup_desc = lookup[(x / CHUNK_SIZE) + lookup_desc_width * (y / CHUNK_SIZE)];
  //  0  1  2  3
  //  4  5  6  7
  //  8  9 10 11
  // 12 13 14 15
  std::uint32_t offset = x % CHUNK_SIZE + (CHUNK_SIZE * (y % CHUNK_SIZE));

  AltitudePack (*altitudes_packed)[8] = reinterpret_cast<AltitudePack (*)[8]>(altitudes);

  std::uint8_t altitude;
  if (lookup_desc.altitudes_index < packed_altitudes_size) {
    // end of the float data
    // half size float data
    // n and n + 1 share the same byte where n is even
    // then we mask/shift to get the 4 bits for even or odd
    AltitudePack altitude_pack = altitudes_packed[lookup_desc.altitudes_index][offset / 2]
    altitude = x % 2 == 0 ? altitude_pack.even : altitude_pack.odd;
  } else {
    // beginning of the float data
    // full size float data
    // 8 bits per offset
    std::uint8_t (*altitudes_unpacked)[16] = reinterpret_cast<std::uint8_t (*)[16]>(altitudes_packed + packed_altitudes_size);
    altitude = altitudes_unpacked[lookup_desc.altitudes_index - packed_altitudes_size][offset];
  }
  
  return lookup_desc.horizon + altitude;
}
```
