`GameSetup.exe` uses a file called `setup.cfg`.

```cpp
#include <std/sys.pat>
#include <type/types/rust.pat>

struct SetupCfgHeader {
    /// Required to be 0x80000003 in FUEL
    u32 version;
    u32 bitmap_offset;
    u32 bitmap_size;
    u32 ico_offset;
    u32 ico_size;
    u32 y_offset;
    u32 y_size;
    char16 game_name[];
};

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
    SetupCfgHeader setup_cfg_header @ 0x0;
    u32 x[21] @ 0x21C;
    char16 trtext[1024] @ 0xA1C;
    char16 docs[1024] @ 0x121C;
    char16 game_ico[1024] @ 0x1A1C;
    u32 contexts_count @ 0x221C;
    u32 a @ 0x2220;
    u32 b @ 0x2224;
    u32 c @ 0x2228;
    u32 d @ 0x222C;
    char16 secu_launcher[512] @ 0x2230;
    /// Used with OleLoadPicture
    u8 bitmap[setup_cfg_header.bitmap_size] @ setup_cfg_header.bitmap_offset;
    /// Embedded .ico file
    u8 ico[setup_cfg_header.ico_size] @ setup_cfg_header.ico_offset;
    Context contexts[contexts_count] @ u64((u64(setup_cfg_header.y_offset >> 31) << 32) | u64(setup_cfg_header.y_offset));
};

SetupCfg setup_cfg @ 0x0;
```