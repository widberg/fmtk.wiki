`GameSetup.exe` uses a file called `setup.cfg`.

```cpp
#include <type/types/rust.pat>

struct SetupCfgHeader {
    /// Required to be 0x80000003 in FUEL
    u32 version;
    u32 bitmap_offset;
    u32 bitmap_size;
    u32 unk0;
    u32 unk1;
    u32 size2;
    u32 unk3;
    char16 game_name[];
};

struct SetupCfgLauncher {
    u32 count;
    u32 b;
    u32 c;
    u32 d;
    u32 e;
    char16 launcher_executable[];
};

struct Y {
    u32 c;
    u8 yy[16 * c];
};

struct SetupCfg {
    SetupCfgHeader setup_cfg_header @ 0x0;
    u8 bitmap[setup_cfg_header.bitmap_size] @ setup_cfg_header.bitmap_offset;
    u32 x[21] @ 0x21C;
    SetupCfgLauncher setup_cfg_launcher @ 0x221C;
    Y y[setup_cfg_launcher.count] @ u64((u64(setup_cfg_header.size2 >> 31) << 32) | u64(setup_cfg_header.size2));
};

SetupCfg setup_cfg @ 0x0;
```