[Chum World WARP](https://github.com/Jellonator/chum-world/wiki/WARP)

Skybox

```cpp
struct Warp_Z : ResourceObject_Z
{
    std::uint32_t materialCRC32;
    struct Vector
    {
        float x;
        float z;
        float y;
    } vertices[8];
    float u24;
        // 1
    float u25;
        // 0
    float radius;
        // 50
    Vec2f texcoords[4];
};
```
