[Chum World MATERIALOBJ](https://github.com/Jellonator/chum-world/wiki/MATERIALOBJ)

```cpp
struct MaterialObj_Z : ResourceObject_Z
{
    std::uint32_t entryCount;
    struct Entry
    {
        std::uint32_t arrayNameCRC32;
            // MaterialAnim_Zs are accessed by index
        std::uint32_t materialAnimCRC32sCount;
        std::uint32_t materialAnimCRC32s[materialAnimCRC32sCount];
    } entries[entryCount];
};
```
