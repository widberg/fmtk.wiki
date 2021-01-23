In the future this page will contain a 010 Hex Editor Template file or similar format to describe the DPC file format specification. For the time being I have very little idea how the DPC files are formatted and so the included projects `dpc` and `dpcinfo` are being used to research the format.

All references in this specification to the CRC32 hashing function refer to the [custom crc32 implementation defined in the appendix](https://github.com/widberg/fmtk/wiki/Appendix#custom-crc32). Similarly, all references in this specification to the LZ compression algorithm refer to the [custom LZ implementation defined in the appendix](https://github.com/widberg/fmtk/wiki/Appendix#custom-lz-compression).

# Primary Header

```c
struct PrimaryHeader
{
    char versionString[256];
    std::uint32_t isNotRTC;
    std::uint32_t unitCount;
    std::uint32_t unknown0;
    std::uint32_t unknown1;
    std::uint32_t paddedSize;
    std::uint32_t versionPatch;
    std::uint32_t versionMinor;
    UnitDescription unitDescriptions[64];
    std::uint32_t tailCountUnknown0;
    std::uint32_t tailCountUnknown1;
    std::uint32_t incrediBuilderUnknown0;
    std::uint32_t incrediBuilderUnknown1;
    std::uint32_t incrediBuilderUnknown2;
    std::uint32_t incrediBuilderUnknown3;
    std::uint32_t incrediBuilderUnknown4;
    std::uint32_t incrediBuilderUnknown5;
    char incrediBuilderString[128];
    std::uint8_t padding[64];
};
```

# Unit Header

```c
struct UnitHeader
{
    std::uint32_t u0;
    std::uint32_t u1;
    std::uint32_t u2;
    std::uint32_t u3;
    std::uint32_t u4;
    std::uint32_t crc32;
    std::uint32_t crc32Unknown0;
};
```

# Tail Header

```c
struct TailHeader
{
    std::uint32_t unknown0;
    std::uint32_t alignment;
    std::uint32_t unknown1;
    std::uint32_t unknown2;
};
```

# Resource Header

```c
struct ResourceHeader
{
    std::uint32_t dataSize;
    std::uint32_t unknown0;
    std::uint32_t decompressedSize;
    std::uint32_t compressedSize;
    std::uint32_t resourceType;
    std::uint32_t crc32;
};
```