[Chum World OMNI](https://github.com/Jellonator/chum-world/wiki/OMNI)  
[ImFUEL Omni_Z](https://github.com/widberg/ImFUEL/blob/master/patterns/Omni_Z.hexpat)

Omni Light

```cpp
struct Omni_Z : Object_Z {
    Mat4f scaleMat;
    Mat4f translationMat;
    Mat4f trsMat;
    crc32_t materialAnimCRC320;
        // Observed to contain a materialAnimCRC32
    crc32_t materialAnimCRC321;
        // Observed to contain zero
};
```
