[ImFUEL Fonts_Z](https://github.com/widberg/ImFUEL/blob/master/patterns/Fonts_Z.hexpat)

```cpp
struct Fonts_Z : ResourceObject_Z {
    Map<std::uint32_t, struct Character {
        std::uint32_t materialIndex;
            // Index in the materialCRC32s table of the material with this character
        float point;
        float height;
        float y;
        float x;
        float width;
    }> characters;
        // id may be ASCII or Unicode?
    PascalArray<crc32_t> materialCRC32s;
};
```
