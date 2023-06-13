[zouna-templates-docs rat/MeshDataPc_Z](https://github.com/SabeMP/zouna-templates-docs/blob/master/templates/rat/MeshDataPc_Z.bt)  
[zouna-templates-docs wall-e/MeshDataPc_Z](https://github.com/SabeMP/zouna-templates-docs/blob/master/templates/wall-e/MeshDataPc_Z.bt)  
[ImFUEL MeshData_Z](https://github.com/widberg/ImFUEL/blob/master/patterns/MeshData_Z.hexpat)

This is a [Data Class](https://github.com/widberg/fmtk/wiki/Data-Classes).

```cpp
struct MeshData_Z : ResourceObject_Z {
    std::uint32_t notTRAFFIC_TMorP_MOTO;
        // bool 0/1
        // 0 for TRAFFIC_TM and P_MOTO
        // 1 for things like THE_INTRO and vehicles
    std::uint32_t zero0;
    std::uint32_t zero1;
    std::uint32_t zero2;
    std::uint32_t zero3;
};
```