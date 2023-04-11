Default controls mapping

```cpp
// ImHex pattern
// DftMap_map.hexpat

#include <type/types/rust.pat>

struct Action {
    u32 primary;
    u32 secondary;
    u32 controls_index;
};

struct Context {
    u32 count;
    Action actions[count];
};

struct Controls {
    u32 count;
    Context contexts[count];
};

struct DftMap_map {
    u16 size;
    padding[2];
    u32 nb_player;
    Controls controls[nb_player];
};

DftMap_map dft_map_map @ 0x0;
```
