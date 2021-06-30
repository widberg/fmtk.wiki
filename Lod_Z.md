[Chum World LOD](https://github.com/Jellonator/chum-world/wiki/LOD)

```cpp
struct Lod_Z : Object_Z
{
    std::uint32_t unknown0Count;
    struct Unknown0
    {
        float a;
        float b;
        float c;
        float d;
        std::uint32_t e;
        float f;
    } unknown0s[unknown0Count];
    std::uint32_t unknown1Count;
    struct Unknown1
    {
        float a;
        float b;
        float c;
        float d;
        float e;
        float f;
        float g;
        float h;
        float i;
        float j;
        float k;
        float l;
        float m;
        float n;
        float o;
        float p;
        std::uint32_t q;
        float r;
    };
    std::uint32_t unknown2Count;
    std::uint32_t unknown3Count;
    float u0;
    std::uint32_t skinCRC32Count;
    std::uint32_t skinCRC32s[skinCRC32Count];
    std::uint32_t u1;
    std::uint32_t u3;
    std::uint32_t unknown2Count;
    struct Unknown2
    {
        std::uint32_t soundEntryCount;
        struct SoundEntry
        {
            std::uint32_t id;
            std::uint32_t soundCRC32;
        } soundEntries[soundEntryCount];
    } unknown2s[unknown2Count];
    std::uint32_t zero;
};
```
