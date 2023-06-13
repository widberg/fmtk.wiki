[ImFUEL RotShapeData_Z](https://github.com/widberg/ImFUEL/blob/master/patterns/RotShapeData_Z.hexpat)

This is a [Data Class](https://github.com/widberg/fmtk/wiki/Data-Classes).

```cpp
struct RotShapeData_Z : ObjectDatas_Z {
    ObjectDatasFlags flags;
    /// Same size as origins in the corresponding RotShape_Z
    DynArray_Z<u16> zeros;
    std::assert(all_eq(zeros, 0), "!all_eq(zeros, 0)");
    u8 pad[zeros.size * 28];
    std::assert(all_eq(pad, 0xFF), "!all_eq(pad, 0xFF)");
};
```
