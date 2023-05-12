[Chum World GAMEOBJ](https://github.com/Jellonator/chum-world/wiki/GAMEOBJ)  
[zouna-templates-docs rat/GameObj_Z](https://github.com/SabeMP/zouna-templates-docs/blob/master/templates/rat/GameObj_Z.bt)  
[zouna-templates-docs wall-e/GameObj_Z](https://github.com/SabeMP/zouna-templates-docs/blob/master/templates/wall-e/GameObj_Z.bt)  
[ImFUEL GameObj_Z](https://github.com/widberg/ImFUEL/blob/master/patterns/GameObj_Z.hexpat)

```cpp
struct GameObj_Z : ResourceObject_Z {
    PascalArray<struct Prefab {
        PascalStringNULL str;
            // String contents of the child
            // NULL terminated
        std::uint32_t inWorld;
            // bool 0/1
            // 0 when the str is PIPO or empty or other values
            // 1 when its a vehicle name or something
            // maybe related to when the object is physical?
        PascalArray<crc32_t> crc32s;
            // Child objects in the hierarchy
    }> prefabs;
};
```
