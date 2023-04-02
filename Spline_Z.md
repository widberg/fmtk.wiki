[Chum World SPLINE](https://github.com/Jellonator/chum-world/wiki/SPLINE)  
[ImFUEL Spline_Z](https://github.com/widberg/ImFUEL/blob/master/patterns/Spline_Z.hexpat)

```cpp
struct Spline_Z : Object_Z {
    PascalArray<Vec3f> vertices;
    PascalArray<struct SplineSection {
        std::uint16_t P[2];
        std::uint16_t T[2];
        std::uint32_t flags;
        float length;
        struct SplineSubsection {
            Vec3f point1;
            Vec3f point2;
            float length;
        } splineSubsections[8];
    }> splineSections;
    Vec4f vec;
        // (1, 0, 0, 1)
    float length;
};
```
