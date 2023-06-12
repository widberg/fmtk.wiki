[Chum World CAMERA](https://github.com/Jellonator/chum-world/wiki/CAMERA)  
[ImFUEL Camera_Z](https://github.com/widberg/ImFUEL/blob/master/patterns/Camera_Z.hexpat)

```cpp
struct Camera_Z : Object_Z {
    std::assert(type == ObjectType::Camera_Z, "type != ObjectType::Camera_Z");
    /// radians
    f32 angle_of_view;
    std::assert(angle_of_view == 0.8726646304130554, "angle_of_view != 0.8726646304130554");
    /// Near plane?
    f32 zero;
    std::assert(zero == 0, "zero != 0");
    /// Target?
    Name_Z node_name;
};
```
