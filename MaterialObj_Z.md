[Chum World MATERIALOBJ](https://github.com/Jellonator/chum-world/wiki/MATERIALOBJ)

```cpp
struct MaterialObj_Z : ResourceObject_Z
{
    std::uint32_t entryCount;
    struct Entry
    {
        crc32_t arrayNameCRC32;
            // MaterialAnim_Zs are accessed by index and array name
        PascalArray<crc32_t> materialAnimCRC32s;
    } entries[entryCount];
};
```
