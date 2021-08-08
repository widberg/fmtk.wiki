[Chum World LIGHT](https://github.com/Jellonator/chum-world/wiki/LIGHT)

```cpp
struct LightData_Z : ResourceObject_Z
{
    std::uint32_t option;
        // 0/1
    Vec3f facing;
        // normalized
    Vec3f color;
        // rgb
        // not normalized
    Vec3i32 unknown2;
        // (-1, -1, -1)/(0, 0, 0)
    std::uint32_t flag;
        // 0x00200000 if option = 0
        // 0x00400000 if option = 1
    Vec3f unknown3;
        // not normalized
};
```
