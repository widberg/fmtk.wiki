[Chum World SPLINE](https://github.com/Jellonator/chum-world/wiki/SPLINE)  
[ImFUEL Spline_Z](https://github.com/widberg/ImFUEL/blob/master/patterns/Spline_Z.hexpat)

[Wikipedia Spline (Mathematics)](https://en.wikipedia.org/wiki/Spline_(mathematics))  
[Wikipedia Quadratic Bézier Curves](https://en.wikipedia.org/wiki/B%C3%A9zier_curve#Quadratic_B.C3.A9zier_curves)

The [spline_z_visualizer.py](https://gist.github.com/widberg/9e4a41227f3af1640e0d4c7127dc0cdd#file-spline_z_visualizer-py) script is able to visualize `Spline_Z` data using Matplotlib.

Collection of quadratic 3D Bezier curve segments

```cpp
struct Spline_Z : Object_Z {
    PascalArray<Vec3f> vertices;
    PascalArray<struct SplineSegment {
        std::uint16_t P[2];
        std::uint16_t T[2];
            // P and T contain indices into vertices
            // Control points { P[0], T[0], T[1], P[1] }
        std::uint32_t flags;
        float length;
            // Length of the spline segment
        struct SplineSegmentSubdivision {
            Vec3f P[2];
                // Endpoints of the line segment
            float length;
                // Length of the line segment
                // Distance between P[0] and P[1]
        } splineSegmentSubdivisions[8];
            // Approximation of the spline segment divided into 8 line segments
            // P[0] of a subdivision will always be equal to P[1] of the previous subdivision if one exists
    }> splineSegments;
        // Array of quadratic 3D Bezier curves that make up this spline
        // P[0] of a segment will always be equal to P[1] of the previous segment if one exists
    Vec4f vec;
        // (1, 0, 0, 1)
    float length;
        // Length of the spline
};
```
