```cpp
struct RotShapeData_Z : ResourceObject_Z
{
    std::uint32_t one;
        // Always 1
    PascalArray<std::uint16_t> shorts;
    std::uint8_t padding[shorts.size * 28];
        // 0xFF
};
```
