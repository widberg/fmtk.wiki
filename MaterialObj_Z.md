[Chum World MATERIALOBJ](https://github.com/Jellonator/chum-world/wiki/MATERIALOBJ)

```cpp
struct MaterialObj_Z : ResourceObject_Z {
    Map<crc32_t, PascalArray<crc32_t>> entries;
        // Map from array name crc32s to arrays of MaterialAnim_Zs
        // MaterialAnim_Zs are accessed by array name and index in that array
};
```
