[ImZouna Fonts_Z](https://github.com/widberg/ImZouna/blob/master/patterns/fuel/Fonts_Z.hexpat)

The [zouna_utf8.py](https://gist.github.com/widberg/64a19a2708aefd8861a0b268df54c3ed#file-zouna_utf8-py) script can convert between UTF-8 bytes and Zouna font character IDs.

The [SamuraiOndo/fonts_zeditor](https://github.com/SamuraiOndo/fonts_zeditor) repository can edit font files.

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

/// ID is the UTF-8 representation of the character stored in reverse order with null bytes as padding
/// See https://gist.github.com/widberg/64a19a2708aefd8861a0b268df54c3ed#file-zouna_utf8-py to convert between ids and UTF-8
using CharacterID = u32;

struct Fonts_Z : ResourceObject_Z {
    Map_Z<CharacterID, Character> characters;
    DynArray_Z<Name_Z> material_names;
};
```

Fonts included in the game file include [FUELETICA](FUELETICA)

![data0](https://github.com/widberg/fmtk/assets/6676723/fb580a76-3424-44bd-afe2-67d0242be9a9)  
![data1](https://github.com/widberg/fmtk/assets/6676723/d2321a7d-2784-40e3-9f91-36b48997615a)  
![data3](https://github.com/widberg/fmtk/assets/6676723/10628114-e0d7-4437-97d8-52bb4987c417)  
![data5](https://github.com/widberg/fmtk/assets/6676723/2b2a65c0-40b8-4155-95fa-d0e1b1e5aaf3)  
![data8](https://github.com/widberg/fmtk/assets/6676723/4d78dfb2-7bb2-4c4e-91b2-a9f972abe7d9)  

and another font

![data2](https://github.com/widberg/fmtk/assets/6676723/1e2f600d-3adb-427b-b7b8-76e49e96413e)  
![data4](https://github.com/widberg/fmtk/assets/6676723/32c6890e-64bd-4b0b-9e60-46c41f9ea1a7)  
![data6](https://github.com/widberg/fmtk/assets/6676723/4d6c957e-bab4-4feb-a451-28804bae50e3)  
![data7](https://github.com/widberg/fmtk/assets/6676723/36ee2a09-7801-4ddd-bab3-8c6d7c08339f)  

See also: [Debug Font](Debug-Font) and [FUELETICA](FUELETICA)
