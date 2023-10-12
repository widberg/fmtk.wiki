[Chum World OMNI](https://github.com/Jellonator/chum-world/wiki/OMNI)  
[ImZouna Omni_Z](https://github.com/widberg/ImZouna/blob/master/patterns/fuel/Omni_Z.hexpat)

Omni Light

```cpp
struct Omni_Z : Object_Z {
    std::assert(type == ObjectType::Omni_Z, "type != ObjectType::Omni_Z");
    Mat4f scale_matrix;
    Mat4f translation_matrix;
    Mat4f trs_mat;
    Name_Z material_anim_name0;
    Name_Z material_anim_name1;
};
```
