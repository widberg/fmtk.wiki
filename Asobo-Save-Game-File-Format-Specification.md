```cpp
struct SaveGame
{
    std::uint32_t four;
        // Always 4
        // Written by xlive
    std::uint32_t bufferCRC32Checksum0;
        // CRC-32 Checksum of the buffer
        // Equals bufferCRC32Checksum1
        // Written by xlive
    std::uint8_t buffer[199996];
        // Contains 1 SaveGameData starting at &buffer[0] and filling the buffer
    std::uint32_t bufferCRC32Checksum1;
        // CRC-32 Checksum of the buffer
        // Equals bufferCRC32Checksum0
};
```

```cpp
struct SaveGameData
{
    std::uint32_t dataSize;
    std::uint8_t data[dataSize - 4];
        // dataSize is part of the data so we subtract its size from the data array
    std::uint8_t zeros[199996 - dataSize - 1];
        // Filled with 0x00
    std::uint8_t equals61;
        // Always equals 61
};
```