[Chum World COLLISIONVOL](https://github.com/Jellonator/chum-world/wiki/COLLISIONVOL)  
[zouna-templates-docs rat/CollisionVol_Z](https://github.com/SabeMP/zouna-templates-docs/blob/master/templates/rat/CollisionVol_Z.bt)  
[zouna-templates-docs wall-e/CollisionVol_Z](https://github.com/SabeMP/zouna-templates-docs/blob/master/templates/wall-e/CollisionVol_Z.bt)  
[ImFUEL CollisionVol_Z](https://github.com/widberg/ImFUEL/blob/master/patterns/CollisionVol_Z.hexpat)

```cpp
struct CollisionVolInfo {
    Mat4f local_transform;
    Mat4f local_transform_inverse;
};

struct CollisionVol_Z : Object_Z {
    std::assert(type == ObjectType::CollisionVol_Z, "type != ObjectType::CollisionVol_Z");
    DynArray_Z<CollisionVolInfo> collision_vol_info;
    std::assert(collision_vol_info.size == 1, "collision_vol_info.size != 1");
    Name_Z in_message_id;
    std::assert(in_message_id == 0, "in_message_id != 0");
    Name_Z out_message_id;
    std::assert(out_message_id == 0, "out_message_id != 0");
    Name_Z node_name_params[12];
    std::assert(all_eq(node_name_params, 0), "!all_eq(node_name_params, 0)");
    f32 float_params[12];
    std::assert(all_eq(float_params, 0), "!all_eq(float_params, 0)");
    DynArray_Z<Name_Z> anim_frame_names;
    std::assert(anim_frame_names.size == 0, "anim_frame_names.size != 0");
    DynArray_Z<Name_Z> material_anim_names;
    std::assert(material_anim_names.size == 0, "material_anim_names.size != 0");
    Name_Z volume_type;
    /// Delay between when StartNodeAnims is called and the animFrames actually start playing
    f32 delay;
    std::assert(delay == 0, "delay != 0");
};
```