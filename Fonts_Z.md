```cpp
struct Fonts_Z : ResourceObject_Z
{
    std::uint32_t characterCount;
    struct Character
    {
        std::uint32_t id;
            // Maybe ascii or unicode
        std::uint32_t materialIndex;
            // Index in the materialCRC32s table of the material with this character
        float point;
        float height;
        float y;
        float x;
        float width;
    } characters[characterCount];
    std::uint32_t materialCRC32Count;
    std::uint32_t materialCRC32s[materialCRC32Count];
};
```
