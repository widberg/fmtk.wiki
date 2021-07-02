[Chum World LIGHT](https://github.com/Jellonator/chum-world/wiki/LIGHT)

```cpp
struct LightData_Z : ResourceObject_Z
{
    std::uint32_t unknown0;
        // 0/1
    Vec3f color;
        // normalized rgb
    Vec3f unknown1;
        // not normalized
    Vec3i32 unknown2;
        // (-1, -1, -1)/(0, 0, 0)
    std::uint32_t unknownFlag;
        // 0x00200000 if unknown0 = 0
        // 0x00400000 if unknown0 = 1
    Vec3f unknown3;
        // not normalized
};
```
