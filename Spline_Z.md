[Chum World SPLINE](https://github.com/Jellonator/chum-world/wiki/SPLINE)  
[ImZouna Spline_Z](https://github.com/widberg/ImZouna/blob/master/patterns/fuel/Spline_Z.hexpat)

[Wikipedia Spline (Mathematics)](https://en.wikipedia.org/wiki/Spline_(mathematics))  
[Wikipedia Quadratic Bézier Curves](https://en.wikipedia.org/wiki/B%C3%A9zier_curve#Quadratic_B.C3.A9zier_curves)

[The Continuity of Splines](https://www.youtube.com/watch?v=jvPPXbo87ds)  
[The Beauty of Bézier Curves](https://www.youtube.com/watch?v=aVwxzDHniEw)  

The [spline_z_visualizer.py](https://gist.github.com/widberg/9e4a41227f3af1640e0d4c7127dc0cdd#file-spline_z_visualizer-py) script is able to visualize `Spline_Z` and `SplineGraph_Z` data using Matplotlib.

Collection of quadratic 3D Bezier curve segments

```rust
struct SplineSegmentSubdivision {
    /// Endpoints of the line segment
    Vec3f P[2];
    /// Length of the line segment
    /// Distance between P[0] and P[1]
    f32 length;
};

struct SplineSegment {
    /// P and T contain indices into points
    /// Control points { P[0], T[0], T[1], P[1] }
    u16 P[2];
    u16 T[2];
    /// 0x10000000
    /// 0x30000000
    u32 flags;
    std::assert(flags == 0x10000000 || flags == 0x30000000, "flags != 0x10000000,0x30000000");
    /// Length of the spline segment
    f32 length;
    /// Approximation of the spline segment divided into 8 line segments
    /// P[0] of a subdivision will always be equal to P[1] of the previous subdivision if one exists
    SplineSegmentSubdivision spline_segment_subdivisions[8];
};

struct Spline_Z : Object_Z {
    std::assert(type == ObjectType::Spline_Z, "type != ObjectType::Spline_Z");
    DynArray_Z<Vec3f> points;
    DynArray_Z<SplineSegment> spline_segments;
    /// (1, 0, 0, 1)
    Vec4f vec;
    /// Length of the spline
    f32 length;
};
```
