```cpp
struct GwRoad_Z : ResourceObject_Z
{
    // thiscall 007DAAF0
    // thiscall 008145A0
    // thiscall 006CFEA0
    // end thiscall
    std::uint32_t roadCount;
    Vec2f genRoadMin;
    Vec2f genRoadMax;
    struct Road
    {
        std::uint8_t type;
        std::uint16_t pointCount;
        struct Point
        {
            std::uint32_t encodedVec2hf;
            std::uint8_t a;
        } points[pointCount];
    } roadss[roadCount];
    std::uint32_t unknown5Count;
    Vec2f unknown5Min;
    Vec2f unknown5Max;
    struct Unknown5
    {
        std::uint32_t unknown0;
        std::uint32_t unknown1;
        std::uint32_t unknown2;
        std::uint32_t unknown3;
        std::uint32_t unknown4;
        std::uint32_t unknown5;
        std::uint32_t unknown6;
        std::uint32_t unknown7;
        std::uint32_t unknown8s[unknown0 & 0xFFFF];
    } unknown5s[unknown5Count];
    crc32_t unknownCRC32;
};
```

```cpp
//------------------------------------------------
//--- 010 Editor v11.0.1 Binary Template
//------------------------------------------------

struct GwRoad_Z
{
    uint32 roadCount;
    float genRoadMin[2];
    float genRoadMax[2];
    struct Road
    {
        byte type;
        uint16 pointCount;
        struct Point
        {
            uint32 encodedVec2hf;
            byte a;
        } points[pointCount];
    }roads[roadCount] <optimize=false>;
    uint32 unknown5Count;
    float unknown5Min[2];
    float unknown5Max[2];
    struct Unknown5
    {
        uint32 unknown0;
        uint32 unknown1;
        uint32 unknown2;
        uint32 unknown3;
        uint32 unknown4;
        uint32 unknown5;
        uint32 unknown6;
        uint32 unknown7;
        uint32 unknown8s[unknown0 & 0xFFFF];
    } unknown5s[unknown5Count];
    uint32 unknownCRC32;
} gwroad;
```
