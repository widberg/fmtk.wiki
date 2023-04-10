`GameSetup.exe` uses a file called `setup.cfg` to store image data and some other stuff.

```cpp
// ImHex Pattern
// setup_cfg.hexpat

#include <std/sys.pat>
#include <type/types/rust.pat>

struct Action {
    i16 a;
    i16 b;
    i16 c;
    i16 d;
    i16 e;
    i16 f;
    u32 g;
};

struct Context {
    u32 count;
    Action actions[count];
};

struct SetupCfg {
    /// Required to be 0x80000003 in FUEL
    u32 version;
    /// Offset to the bitmap variable
    u32 bitmap_offset;
    /// Size of the bitmap variable
    u32 bitmap_size;
    /// Offset to the ico variable
    u32 ico_offset;
    /// Size of the ico variable
    u32 ico_size;
    /// Offset to the contexts variable
    u32 contexts_offset;
    /// Size of the contexts variable
    u32 contexts_size;
    /// "FUEL"
    char16 game_name[256];
    u32 x[21];
    padding[2048 - sizeof(x)];
    /// ".\trtext\"
    char16 trtext_path[1024];
    /// "U:\Docs\Licences_Projets\ATV_OUTLAWED\ART\INTERFACE\INTERFACE_PAGES\Image installeur\800x285.bmp"
    char16 bitmap_path[1024];
    /// ".\Game.Ico"
    char16 game_ico_path[1024];
    /// Number of contexts
    u32 contexts_count;
    u32 a;
    u32 b;
    u32 c;
    u32 d;
    /// "SecuLauncher.exe"
    char16 secu_launcher_path[256];
    /// Used with OleLoadPicture
    u8 bitmap[bitmap_size];
    /// Embedded .ico file
    /// Same Icon as the game
    u8 ico[ico_size];
    Context contexts[contexts_count];
};

SetupCfg setup_cfg @ 0x0;
```

## Bitmap

The 800x285 bitmap data stored in the `bitmap` variable is shown below. This bitmap is presumably the one stored in the file referenced by `bitmap_path`.

![FUEL Bitmap](https://i.imgur.com/d1RFQRW.png)

## Ico

The 64x64 largest icon in the `ico` variable embedded .ico file is shown below. This ico is presumably the one stored in the file referenced by `game_ico_path`.

![FUEL Icon](https://i.imgur.com/YaMzinS.png)