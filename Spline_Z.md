[Chum World SPLINE](https://github.com/Jellonator/chum-world/wiki/SPLINE)

```cpp
struct Spline_Z : Object_Z
{
    PascalArray<Vec3f> vertices;
    std::uint32_t splineSectionCount;
    struct SplineSection
    {
        std::uint16_t p1;
        std::uint16_t p2;
        std::uint16_t p1_t;
        std::uint16_t p2_t;
        std::uint32_t unknown0;
        float length;
        struct SplineSubsection
        {
            Vec3f point1;
            Vec3f point2;
            float length;
        } splineSubsections[8];
    } splineSections[splineSectionCount];
    float unknown0[4];
    float length;
};
```
