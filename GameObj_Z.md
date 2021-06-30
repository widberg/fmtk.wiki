[Chum World GAMEOBJ](https://github.com/Jellonator/chum-world/wiki/GAMEOBJ)

```cpp
struct GameObj_Z : ResourceObject_Z
{
    std::uint32_t childCount;
        // Number of children
    struct Child
    {
        std::uint32_t strLen;
            // Size of the string contents of the child
        char str[strLen];
            // String contents of the child
            // NULL terminated
        std::uint32_t inWorld;
            // bool 0/1
            // 0 when the str is PIPO or empty or other values
            // 1 when its a vehicle name or something
            // maybe related to when the object is physical?
        std::uint32_t crc32Count;
        std::uint32_t crc32s[crc32Count];
    } children[childCount];
};
```
