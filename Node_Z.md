[Chum World NODE](https://github.com/Jellonator/chum-world/wiki/NODE)  
[zouna-templates-docs rat/Node_Z](https://github.com/CMebaS/zouna-templates-docs/blob/master/templates/rat/Node_Z.bt)

```cpp
struct Node_Z : ResourceObject_Z
{
    crc32_t parentCRC32;
    crc32_t childNodeCRC32;
    crc32_t prevSibling;
    crc32_t nextSibling;
    crc32_t lodCRC32;
    crc32_t lodDataCRC32;
    crc32_t unusedcrc32;
    crc32_t unusedcrc320;
    crc32_t unusedcrc321;
    crc32_t unusedcrc322;
    Quat rotation;
        // Normalized
    Vec3f translation;
    std::uint32_t flags;
        // OR'd with 0x80 on load
    Mat4f worldTransformMat4;
    std::int32_t refs[8];
        // Mostly -1 and 0
        // [-1, -1, -1, -1, -1, -1, 0, 0, -1]
    std::int16_t negative_four;
        // -1 in the file
        // Set to -4 on load
    Mat4f localTransformMat4;
};
```

```cpp
//------------------------------------------------
//--- 010 Editor v11.0.1 Binary Template
//------------------------------------------------

struct Node_Z
{
    uint32 header[7];
    uint32 parentCRC32;
    uint32 childNodeCRC322;
    uint32 prevSibling;
    uint32 nextSibling;
    uint32 lodCRC32;
    uint32 lodDataCRC32;
    uint32 handle0;
    uint32 handle1;
    uint32 handle2;
    uint32 handle3;
    float rotation[4];
    float translation[3];
    uint32 flag;
    float worldTransformMat4[16];
    int32 refs[8];
    int16 negative_four;
    float localTransformMat4[16];
} node;
```

<details><summary>Node_Z_Alt</summary>
<p>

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

</p>
</details>