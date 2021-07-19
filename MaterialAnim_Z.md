[Chum World MATERIALANIM](https://github.com/Jellonator/chum-world/wiki/MATERIALANIM)

```cpp
struct MaterialAnim_Z : ResourceObject_Z
{
    PascalArray<Vec2f> keyframedVec2fs;
    std::uint16_t keyframedVec3fs0flag;
    PascalArray<Vec3f> keyframedVec3fs0;
    std::uint16_t keyframedVec3fs1flag;
    PascalArray<Vec3f> keyframedVec3fs1;
    std::uint16_t colors4flag;
    std::uint32_t colors4Count;
    struct Color
    {
        float unknown0;
        std::uin32_t rgba;
    } colors4s[colors4Count];
    std::uint16_t keyframedVec4fs0flag;
    PascalArray<Vec4f> keyframedVec4fs0;
    std::uint16_t keyframedVec4fs1flag;
    PascalArray<Vec4f> keyframedVec4fs1;
    std::uint16_t colors7flag;
    std::uint32_t colors7Count;
    Color colors7s[colors7Count];
    std::uint16_t unknown8flag;
    std::uint32_t unknown8Count;
    struct MaterialAnimZUnknown89
    {
        float unknown0;
        float unknown1;
        float unknown2;
        float unknown3;
        float unknown4;
    } unknown8s[unknown8Count];
    std::uint16_t unknown9flag;
    std::uint32_t unknown9Count;
    MaterialAnimZUnknown89 unknown9s[unknown9Count];
    std::uint16_t unknown10flag;
    std::uint32_t unknown10Count;
    struct MaterialAnimZUnknown1011
    {
        float unknown0;
        float unknown1;
        float unknown2;
        float unknown3;
        float unknown4;
    } unknown10s[unknown10Count];
    std::uint16_t unknown11flag;
    std::uint32_t unknown11Count;
    MaterialAnimZUnknown1011 unknown11s[unknown11Count];
    std::uint32_t materialCRC32;
    float unknown_float;
    std::uint8_t unknown15;
};
```
