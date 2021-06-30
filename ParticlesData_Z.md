```cpp
struct ParticlesData_Z : ResourceObject_Z
{
    std::uint32_t equals257;
        // Always 257
    float positionX;
    float positionY;
    float positionZ;
    float velocityX;
    float velocityY;
    float velocityZ;
    std::uint32_t shortsCount;
    std::uint16_t shorts[shortsCount];
    std::uint32_t zero;
        // Always 0
};
```
