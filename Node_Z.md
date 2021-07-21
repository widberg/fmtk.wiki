[Chum World NODE](https://github.com/Jellonator/chum-world/wiki/NODE)

```cpp
struct Node_Z : ResourceObject_Z
{
    crc32_t parentCRC32;
    crc32_t someNodeCRC320;
    crc32_t someNodeCRC321;
    crc32_t someNodeCRC322;
    crc32_t lodCRC32;
    crc32_t lodDataCRC32;
    std::uint32_t unknown6;
    std::uint32_t unknown7;
    std::uint32_t unknown8;
    float unknown9;
    std::uint8_t unknown10s[32];
    Mat4f mat0;
    std::int16_t unknown11[17];
    Mat4f mat1;
};
```

```cpp
//------------------------------------------------
//--- 010 Editor v11.0.1 Binary Template
//------------------------------------------------

struct Node_Z
{
    uint32 parentCRC32;
    uint32 someNodeCRC320;
    uint32 someNodeCRC321;
    uint32 someNodeCRC322;
    uint32 lodCRC32;
    uint32 lodDataCRC32;
    uint32 unknown6;
    uint32 unknown7;
    uint32 unknown8;
    float unknown9;
    byte unknown10s[32];
    float mat0[16];
    int16 unknown11[17];
    float mat1[16];
} node;
```

```cpp
struct Node_Z_Alt : ResourceObject_Z // >234
{
    // ...
};
```

```cpp
//------------------------------------------------
//--- 010 Editor v11.0.1 Binary Template
//------------------------------------------------

struct Node_Z_Alt
{
    uint32 crc32s[9];
    float mat0[16];
    byte unknown0[208];
    float mat1[16];
    uint32 unknown2;
    uint32 unknown3;
    uint16 unknown4;
    uint32 unknown5;
    uint32 unknown6;
} node;
```