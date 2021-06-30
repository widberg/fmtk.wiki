```cpp
struct LodData_Z : ResourceObject_Z
{
    std::uint8_t unknownByte0;
    std::uint8_t unknownByte1;
    std::uint8_t zeroByte0;
    std::uint8_t zeroByte0;
    std::uint32_t crc32Count;
    std::uint32_t crc32s[crc32Count];
    std::uint32_t zero0;
    std::uint8_t hasMore;
    if (hasMore)
    {
        std::uint8_t padding[24];
            // 0xFF
        std::uint32_t u1;
        std::uint32_t zero1;
        std::uint32_t u2;
        std::uint32_t zero2;
        std::uint32_t zero3;
        std::uint32_t zero4;
        float scaleX;
        float scaleY;
        float scaleZ;
        std::uint32_t zero5;
        std::uint32_t zero6;
        std::uint32_t zero7;
        std::uint32_t u6;
        std::uint32_t zero8;
        std::uint32_t zero9;
        std::uint32_t zero10;
        std::uint32_t zero11;
    }
};
```
