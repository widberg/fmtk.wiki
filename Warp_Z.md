[Chum World WARP](https://github.com/Jellonator/chum-world/wiki/WARP)  
[ImFUEL Warp_Z](https://github.com/widberg/ImFUEL/blob/master/patterns/Warp_Z.hexpat)

Skybox

```cpp
struct Warp_Z : ResourceObject_Z {
    crc32_t materialCRC32;
    Vec3f vertices[8];
    float one;
        // 1
    float zero;
        // 0
    float radius;
        // 50
    Vec2f texcoords[4];
};
```
