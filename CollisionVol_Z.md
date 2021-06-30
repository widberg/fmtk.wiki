[Chum World COLLISIONVOL](https://github.com/Jellonator/chum-world/wiki/COLLISIONVOL)

```cpp
struct CollisionVol_Z : Object_Z
{
    std::uint32_t unknown0;
    Mat4f localTransform;
    Mat4f localTransformInverse;
    std::uint32_t zeros[28];
    crc32_t volumeType;
    std::uint32_t unknown1;
};
```
