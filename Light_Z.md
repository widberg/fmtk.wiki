[Chum World LIGHT](https://github.com/Jellonator/chum-world/wiki/LIGHT)  
[ImZouna Light_Z](https://github.com/widberg/ImZouna/blob/master/patterns/fuel/Light_Z.hexpat)

The class Light_Z is not found in any BigFiles shipped with the game; however, the game still has logic to handle objects of this class.

This has an associated [Data Class](Data-Classes).

```cpp
struct Light_Z : Object_Z {
    Quat rotation;
    Vec3f direction;
    Vec4f color;
    Vec3f ambient;
    Vec3f position;
};
```
