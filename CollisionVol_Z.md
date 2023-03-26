[Chum World COLLISIONVOL](https://github.com/Jellonator/chum-world/wiki/COLLISIONVOL)

```cpp
struct CollisionVol_Z : Object_Z {
    std::uint32_t one;
        // Always 1
    Mat4f localTransform;
    Mat4f localTransformInverse;
    std::uint32_t zeros[28];
    crc32_t volumeType;
    std::uint32_t zero;
        // Always 0
};
```

```cpp
//------------------------------------------------
//--- 010 Editor v11.0.1 Binary Template
//------------------------------------------------

struct CollisionVol_Z
{
    uint32 one;
    float localTransform[16];
    float localTransformInverse[16];
    uint32 zeros[28];
    uint32 volumeType;
    uint32 zero;
} collisionvol;
```