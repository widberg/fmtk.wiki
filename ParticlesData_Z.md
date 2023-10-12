[ImZouna ParticlesData_Z](https://github.com/widberg/ImZouna/blob/master/patterns/fuel/ParticlesData_Z.hexpat)

This is a [Data Class](Data-Classes).

```cpp
struct ParticlesData_Z : ResourceObject_Z {
    std::uint32_t equals257;
        // Always 257
    float positionX;
    float positionY;
    float positionZ;
    float velocityX;
    float velocityY;
    float velocityZ;
    PascalArray<std::uint16_t> shorts;
    std::uint32_t zero;
        // Always 0
};
```
