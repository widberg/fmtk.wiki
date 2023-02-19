[Chum World LOD](https://github.com/Jellonator/chum-world/wiki/LOD)  
[zouna-templates-docs rat/Lod_Z](https://github.com/CMebaS/zouna-templates-docs/blob/master/templates/rat/Lod_Z.bt)

```cpp
struct Lod_Z : Object_Z
{
    std::uint32_t sphereColNodeCount;
    struct SphereColNode
    {
        Vec3f center;
        float radius;
        std::uint32_t flags;
        std::uint32_t linkCRC321;
    } sphereColNodes[sphereColNodeCount];
    std::uint32_t boxColCount;
    struct BoxCol
    {
        Mat4f transformation;
        std::uint32_t flags;
        std::uint32_t linkCRC321;
    } boxCols[boxColCount];
    float closeX;
        // gets fed to the same close function as in mesh
    float closeY;
        // gets fed to the same close function as in mesh
        // always 0
    float radius;
        // bounding sphere radius
    PascalArray<crc32_t> skinCRC32s;
    std::uint32_t zero2;
    std::uint32_t soundEntriesOption;
    if (soundEntriesOption != 0)
    {
        std::uint32_t soundEntryCount;
        struct SoundEntry
        {
            std::uint32_t id;
            std::uint32_t soundCRC32;
        } soundEntries[soundEntryCount];
    }
    std::uint32_t soundEntries1Option;
    if (soundEntries1Option != 0)
    {
        std::uint32_t soundEntry1Count;
        struct SoundEntry1
        {
            std::uint32_t id;
            std::uint32_t soundCRC32;
        } soundEntries1[soundEntry1Count];
    }
    std::uint32_t userDefineCRC321;
};
```

```cpp
//------------------------------------------------
//--- 010 Editor v11.0.1 Binary Template
//------------------------------------------------

struct Lod_Z
{
    uint32 sphereColNodeCount;
    struct SphereColNode
    {
        float center[3];
        float radius;
        uint32 flags;
        uint32 someNameCRC321;
    } sphereColNodes[sphereColNodeCount];
    uint32 boxColCount;
    struct BoxCol
    {
        float transformation[16];
        uint32 flags;
        uint32 someNameCRC321;
    } boxCols[boxColCount];
    float closeX;
    float closeY;
    float radius;
    uint32 count;
    uint32 skinCRC32s[count];
    uint32 zero2;
    uint32 soundEntriesOption;
    if (soundEntriesOption) {
        uint32 soundEntryCount;
        struct SoundEntry
        {
            uint32 id;
            uint32 soundCRC32;
        } soundEntries[soundEntryCount];
    }
    uint32 soundEntries1Option;
    if (soundEntries1Option) {
        uint32 soundEntry1Count;
        SoundEntry soundEntries1[soundEntry1Count];
    }
    uint32 userDefineCRC321;
} lod;
```

<details><summary>Lod_Z_Alt</summary>
<p>

```cpp
//------------------------------------------------
//--- 010 Editor v11.0.1 Binary Template
//------------------------------------------------

struct Lod_Z_Alt
{
    uint32 x;
    uint32 unknown0Count;
    struct Unknown0
    {
        float a;
        float b;
        float c;
        float d;
        uint32 e;
        float f;
    };
    if (x)
    {
        Unknown0 unknownDs;
    }
    uint32 unknownXCount;
    Unknown0 unknown0s[unknownXCount];
    uint32 unknown1Count;
    struct Unknown1
    {
        float transformation[16];
        uint32 q;
        float r;
    } unknown1s[unknown1Count];
    uint32 unknown2;
    uint32 unknown3;
    uint32 unknown4;
    float u0;
    uint32 count;
    uint32 skinCRC32s[count];
    uint32 u1;
    byte soundEntriesOption;
    if (soundEntriesOption) {
        uint32 soundEntryCount;
        struct SoundEntry
        {
            uint32 id;
            uint32 soundCRC32;
        } soundEntries[soundEntryCount];
    }
    byte unknown4Option;
    if (unknown4Option) {
        uint32 unknown4Count;
        struct Unknown4
        {
            uint32 a;
            uint32 b;
        } unknown4s[unknown4Count];
    }
    uint32 unknown5;
} lod;
```

```cpp
//------------------------------------------------
//--- 010 Editor v11.0.1 Binary Template
//------------------------------------------------

struct Lod_Z_Alt_Alt
{
    uint32 x;
    uint32 unknown0Count;
    struct Unknown0
    {
        float a;
        float b;
        float c;
        float d;
        uint32 e;
        float f;
    };
    if (x)
    {
        Unknown0 unknownDs;
    }
    uint32 unknownXCount;
    Unknown0 unknown0s[unknownXCount];
    uint32 unknown1Count;
    struct Unknown1
    {
        float transformation[16];
        uint32 q;
        float r;
    } unknown1s[unknown1Count];
    uint32 unknown2;
    uint32 unknown3;
    uint32 unknown4;
    float u0;
    uint32 count;
    uint32 skinCRC32s[count];
    uint32 u1;
    uint32 soundEntriesOption;
    if (soundEntriesOption) {
        uint32 soundEntryCount;
        struct SoundEntry
        {
            uint32 id;
            uint32 soundCRC32;
        } soundEntries[soundEntryCount];
    }
    uint32 unknown4Option;
    if (unknown4Option) {
        uint32 unknown4Count;
        struct Unknown4
        {
            uint32 a;
            uint32 b;
        } unknown4s[unknown4Count];
    }
    uint32 unknown5;
} lod;
```

</p>
</details>

# LodData_Z

```cpp
struct LodData_Z : ResourceObject_Z
{
    std::uint32_t flags;
        // 0x01000000 - 
        // 0x00000002 - 
        // 0x00004000 - 
        // 0x00003FFF - 
        // 0xFFFFFFFE - 
        // 0x000000FF - 
        // 0xFF000000 - 
        // 0x00001000 - 
    std::uint32_t meshDataCRC32Count;
    std::uint32_t meshDataCRC32s[meshDataCRC32Count];
    std::uint32_t zero0;
        // always 0
    std::uint8_t hasMore;
    if (hasMore)
    {
        std::uint8_t padding[24];
            // 0xFF
        std::uint32_t flags1;
            // 0x009FFC70
            // 0x009FFE70
        std::uint32_t zero1;
            // always 0
        std::uint32_t equals0x004000000;
            // always 0x00400000
        std::uint32_t zero2;
            // always 0
        std::uint32_t zero3;
            // always 0
        std::uint32_t zero4;
            // always 0
        float scaleX;
            // always 1.0
        float scaleY;
            // always 1.0
        float scaleZ;
            // always 1.0
        std::uint32_t zero5;
            // always 0
        std::uint32_t zero6;
            // always 0
        std::uint32_t zero7;
            // always 0
        std::uint32_t equals0x004000001;
            // always 0x00400000
        std::uint32_t zero8;
            // always 0
        std::uint32_t zero9;
            // always 0
        std::uint32_t zero10;
            // always 0
        std::uint32_t zero11;
            // always 0
    }
};
```

```cpp
//------------------------------------------------
//--- 010 Editor v11.0.1 Binary Template
//------------------------------------------------

struct LodData_Z
{
    uint32 flags;
    uint32 meshDataCRC32Count;
    uint32 meshDataCRC32s[meshDataCRC32Count];
    uint32 zero0;
    byte hasMore;
    if (hasMore)
    {
        byte padding[24];
            // 0xFF
        uint32 u1;
        uint32 zero1;
        uint32 u2;
        uint32 zero2;
        uint32 zero3;
        uint32 zero4;
        float scaleX;
        float scaleY;
        float scaleZ;
        uint32 zero5;
        uint32 zero6;
        uint32 zero7;
        uint32 u6;
        uint32 zero8;
        uint32 zero9;
        uint32 zero10;
        uint32 zero11;
    }
} loddata;
```