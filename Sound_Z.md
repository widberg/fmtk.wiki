[Chum World SOUND](https://github.com/Jellonator/chum-world/wiki/SOUND)

```cpp
struct Sound_Z_Header : ResourceObject_Z
{
    std::uint32_t crc32;
    std::uint32_t sampleRate;
// the following fields only exist if sample rate > 0
    std::uint32_t dataSize;
        // Size of the data
    std::uint16_t soundType;
        // potentially flags
        // Values used in FUEL:
        //   * 1
        //   * 3
        //   * 5
        //   * 7
// optional padding
    std::uint16_t zero;
};
```

```cpp
struct Sound_Z
{
    std::uint8_t data[dataSize];
        // Raw signed 16-bit PCM, little-endian, 1 channel audio data
};
```
