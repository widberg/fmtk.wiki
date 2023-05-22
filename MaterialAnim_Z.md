[Chum World MATERIALANIM](https://github.com/Jellonator/chum-world/wiki/MATERIALANIM)  
[ImFUEL MaterialAnim_Z](https://github.com/widberg/ImFUEL/blob/master/patterns/MaterialAnim_Z.hexpat)

```rust
bitfield MaterialAnimFlags {
    FLAG_0 : 1;
    FLAG_1 : 1;
    FLAG_2 : 1;
    FLAG_3 : 1;
    FLAG_4 : 1;
    FLAG_5 : 1;
    FLAG_6 : 1;
    FLAG_7 : 1;
};

struct MaterialAnim_Z : ResourceObject_Z {
    KeyframerHdl_Z bitmap_name_keyframer;
    KeyframerVec2fLinear_Z scroll_keyframer;
    KeyframerVec2fLinear_Z scale_keyframer;
    KeyframerFloatLinearComp_Z rotation_keyframer;
    KeyframerVec3fLinear_Z diffuse_keyframer;
    KeyframerVec3fLinear_Z emission_keyframer;
    KeyframerFloatLinearComp_Z alpha_keyframer;
    KeyframerVec4fLinear_Z vec4f_keyframer0;
    KeyframerVec4fLinear_Z vec4f_keyframer1;
    KeyframerFlag_Z flag_keyframer0;
    KeyframerFlag_Z flag_keyframer1;
    Name_Z base_material_name;
    f32 duration;
    MaterialAnimFlags flags;
};
```
