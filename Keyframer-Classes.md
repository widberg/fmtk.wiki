Bezier vs Linear

To decompress the Compressed Keyframer values, divide the signed 16-bit integers by 2000. This yields normalized quaternions in the case of `KeyframerRot_Z`, so I assume it is the correct conversion but I have not checked the disassembly for confirmation.

## Float Keyframers

```cpp
struct KeyframerFloat_Z {
    std::uint16_t flags;
    PascalArray<struct {
        float time;
        float value;
        float tangentIn;
        float tangentOut;
     }> data;
};

struct KeyframerFloatComp_Z {
    std::uint16_t flags;
    PascalArray<struct {
        float time;
        std::uint16_t value;
        std::uint16_t tangentIn;
        std::uint16_t tangentOut;
        std::uint16_t padding;
    }> data;
};

struct KeyframerFloatLinearComp_Z {
    std::uint16_t flags;
    PascalArray<struct {
        float time;
        std::uint16_t value;
        std::uint16_t padding;
    }> data;
};
```

## Vec2f Keyframer

```cpp
struct KeyframerVec2fLinear_Z {
    std::uint16_t flags;
    PascalArray<struct {
        float time;
        Vec2f data;
    }> data;
};

struct KeyframerVec2fLinearComp_Z {
    std::uint16_t flags;
    PascalArray<struct {
        float time;
        Vec2i16 value;
    }> data;
};
```

## Vec3f Keyframer

```cpp
struct KeyframerVec3fComp_Z {
    std::uint16_t flags;
    PascalArray<struct {
        float time;
        Vec3i16 value;
        Vec3i16 tangentIn;
        Vec3i16 tangentOut;
        std::uint16_t padding;
            // Always 0xFF
    }> data;
};

struct KeyframerVec3fLinear_Z {
    std::uint16_t flags;
    PascalArray<struct {
        float time;
        Vec3f value;
    }> data;
};

struct KeyframerExtVec3f_Z {
    std::uint16_t flags;
    PascalArray<struct {
        std::uint16_t time;
        std::uint16_t flags;
            // 0x80
        Vec3f value;
        Vec3f tangentIn;
        Vec3f tangentOut;
    }> data;
};
```

## Vec4f Keyframer

```cpp
struct KeyframerVec4fLinear_Z {
    std::uint16_t flags;
    PascalArray<struct {
        float time;
        Vec4f value;
    }> data;
};

struct KeyframerVec4fLinearComp_Z {
    std::uint16_t flags;
    PascalArray<struct {
        float time;
        Vec4f value;
            // Even though this struct has Comp in the name
            // The value is not compressed. Strange.
    }> data;
};
```

## Rotation Keyframer

```cpp
struct KeyframerRot_Z {
    PascalArray<struct {
        float time;
        Quati16 rotation;
    }> data;
};
```

## Beszier Rotation Keyframer

```cpp
struct KeyframerBezierRot_Z {
    PascalArray<struct {
        float time;
        std::uint16_t a;
        std::uint16_t b;
        std::uint16_t c;
        std::uint16_t d;
        std::uint16_t e;
        std::uint16_t f;
        std::uint16_t g;
        std::uint16_t h;
        std::uint16_t i;
        std::uint16_t j;
        std::uint16_t k;
        std::uint16_t l;
        std::uint16_t m;
        std::uint16_t n;
        std::uint16_t o;
        std::uint16_t p;
        std::uint16_t q;
        std::uint16_t r;
    }> data;
};
```

## Handle Keyframer

```cpp
struct KeyframerHdl_Z // KeyframerHandle
{
    PascalArray<struct {
        float time;
        crc32_t crc32;
    }> data;
};
```

## Flag Keyframer

```cpp
struct KeyframerFlag_Z {
    PascalArray<struct {
        float time;
        std::uint32_t flag;
    }> data;
};
```

## Message Keyframer

Sends `Message_Z`s

```cpp
struct KeyframerMessage_Z {
    PascalArray<struct {
        float time;
        PascalArray<struct {
            std::uint32_t messageClass;
                // Observed values:
                //   * 12
                //   * 13
                //   * 32
                //   * 36 - Sound_Z related
            crc32_t recieverCRC32;
                // 0
                // Sound_Z crc32s
            std::uint32_t c;
                // Observed values:
                //   * 0
                //   * 15
                //   * 792146210
                //   * 1162695237
                //   * 10295924
            float parameter;
            crc32_t messageID;
        }> data;
    }> data;
};
```
