[Chum World OMNI](https://github.com/Jellonator/chum-world/wiki/OMNI)

Omni Light

```cpp
struct Omni_Z : Object_Z
{
    std::uint32_t data[48];
    crc32_t crc32s[2];
        // [0] has been observed to contain a materialAnimCRC32
        // [1] has been observed to contain zero
};
```
