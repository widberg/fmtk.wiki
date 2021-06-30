[Chum World USERDEFINE](https://github.com/Jellonator/chum-world/wiki/USERDEFINE)

```cpp
struct UserDefine_Z : ResourceObject_Z
{
    std::uint32_t strLen;
        // Size of the string contents of the UserDefine_Z
    char str[strLen];
        // String contents of the UserDefine_Z
        // Not NULL terminated
};
```
