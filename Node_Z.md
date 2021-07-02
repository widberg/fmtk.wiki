[Chum World NODE](https://github.com/Jellonator/chum-world/wiki/NODE)

```cpp
struct Node_Z : ResourceObject_Z
{
    crc32_t parentCRC32;
    crc32_t someNodeCRC320;
    crc32_t someNodeCRC321;
    crc32_t someNodeCRC322;
    crc32_t someCRC320;
    crc32_t someCRC321;
    std::uint32_t unknown6;
    std::uint32_t unknown7;
    std::uint32_t unknown8;
    float unknown9;
    std::uint8_t unknown10s[32];
    Mat4f mat0;
    std::int16_t unknown11[17];
    Mat4f mat1;
    // The following fields are only in the >4 variety
    std::uint8_t data[156];
};
```

```cpp
struct Node_Z : ResourceObject_Z // >234
{
    // ...
};
```
