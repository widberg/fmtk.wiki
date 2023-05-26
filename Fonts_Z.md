[ImFUEL Fonts_Z](https://github.com/widberg/ImFUEL/blob/master/patterns/Fonts_Z.hexpat)

```cpp
struct Character {
    /// Index in the material_names table of the material with this character
    u32 material_index;
    ///  Distance below the baseline to place this character
    /// The higher the value the lower the character
    f32 descent;
    Vec2f top_left_corner;
    Vec2f bottom_right_corner;
};

struct Fonts_Z : ResourceObject_Z {
    /// id may be ASCII or Unicode?
    Map_Z<u32, Character> characters;
    DynArray_Z<Name_Z> material_names;
};
```
