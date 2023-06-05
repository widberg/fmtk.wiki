[Chum World SOUND](https://github.com/Jellonator/chum-world/wiki/SOUND)  
[ImFUEL Sound_Z](https://github.com/widberg/ImFUEL/blob/master/patterns/Sound_Z.hexpat)

```cpp
struct Sound_Z_Header : ResourceObject_Z {
    std::uint32_t sampleRate;
// The following fields only exist if sample rate > 0
// Should always exist in latest version
    std::uint32_t dataSize;
        // Size of the data
    std::uint16_t soundType;
        // Potentially flags or format
        // Values used in FUEL:
        //   * 1
        //   * 3
        //   * 5
        //   * 7
// older versions have 2 extra bytes for aligment
    std::uint16_t zero;
};
```

```cpp
struct Sound_Z {
    std::uint8_t data[__header.dataSize];
        // Raw signed 16-bit PCM, little-endian, 1 channel audio data
};
```
