[Chum World LIGHT](https://github.com/Jellonator/chum-world/wiki/LIGHT)  
[zouna-templates-docs rat/Light_Z](https://github.com/SabeMP/zouna-templates-docs/blob/master/templates/rat/Light_Z.bt)  
[zouna-templates-docs wall-e/Light_Z](https://github.com/SabeMP/zouna-templates-docs/blob/master/templates/wall-e/Light_Z.bt)  
[ImFUEL Light_Z](https://github.com/widberg/ImFUEL/blob/master/patterns/Light_Z.hexpat)

The class Light_Z is not found in any BigFiles shipped with the game; however, the game still has logic to handle objects of this class.

This has an associated [Data Class](https://github.com/widberg/fmtk/wiki/Data-Classes).

```cpp
struct Light_Z : Object_Z {
    Quat rotation;
    Vec3f direction;
    Vec4f color;
    Vec3f ambient;
    Vec3f position;
};
```
