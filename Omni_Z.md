[Chum World OMNI](https://github.com/Jellonator/chum-world/wiki/OMNI)

Omni Light

```cpp
struct Omni_Z : Object_Z
{
    Mat4f scaleMat;
    Mat4f translationMat;
    Mat4f trsMat;
    crc32_t materialAnimCRC32s[2];
        // [0] has been observed to contain a materialAnimCRC32
        // [1] has been observed to contain zero
};
```
