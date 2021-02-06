# Overview

## CAUTION

Any information on this page is subject to change. Something that is labeled as unused may be important in a previously unreached situation and end up being important. Variable and structure names are completely arbitrary and may not properly represent the purpose of the element, read the comments under each element for a more complete understanding of what it does and what values are legal.

## What Is A DPC File?

The Data PC files used in FUEL are asset archives that contain resources such as textures, models, animations, sounds, particle systems, and configuration data for various game elements.

## DPC File Versions

This page only specifies DPC versions v1.220.50.07 to v1.381.67.09 inclusive.

Previous versions of the DPC format are partially specified on the [XeNTaX Wiki](https://wiki.xentax.com/index.php/Asobo_Studio_DPC_DPS).

## DPC File Template

In the future this page will contain a 010 Hex Editor Template file or similar format to describe the DPC file format specification.

## Considerations For CRC32 And LZ

All references in this specification to the CRC32 hashing function refer to the [custom crc32 implementation defined in the appendix](https://github.com/widberg/fmtk/wiki/Appendix#custom-crc32). Similarly, all references in this specification to the LZ compression algorithm refer to the [custom LZ implementation defined in the appendix](https://github.com/widberg/fmtk/wiki/Appendix#custom-lz-compression).

## Unused And Unknowns

Any variable with `unknown` in its name has an undetermined purpose. There may be information in the comment bellow it relating it to other variables or information about patterns observed in its value.

Any variable with `unused` in its name is not used during the unpacking process. This limits the ability to determine what its value represents. There may be information in the comment bellow it relating it to other variables or information about patterns observed in its value. Think of these variables as unknowns that do not need to be known. Feel free to ignore them. Some variables without `unused` in the name are not used in the unpacking process but their purpose is known so they have a descriptive name.

## What Is A Pascal Array?

A Pascal array is any contiguous array of data prefixed by its length. This terminology is a generalization of the commonly used Pascal string which serves an identical function although limits itself to arrays of characters. By prefixing the array with its length the application reading the file may allocate sufficient space for the array before reading it from the file making it more efficient than scanning for a sentinel and seeking back to the beginning of the data after calculating the length of the array using the difference in file pointers from the beginning and end of the array.

## Research Tools

For the time being I have very little idea how the DPC files are formatted so the included projects `dpc` and `dpcinfo` are being used to research the format.

## Endianness

All fields are little-endian unless specified otherwise.

## Padding

All top level structures (PrimaryHeader, Unit, Relational Table, and Resource) are padded with either 0x00 or 0xFF to a size that is a multiple of 2048. Units are padded with 0x00 and all other top level structures are padded with 0xFF. The functions to calculate the padded size of a section and the size of the padding are:

```cpp
std::uint32_t calculatePaddedSize(std::uint32_t unpaddedSize)
{
    return (unpaddedSize + 0x7ff) & 0xfffff800;
}

std::uint32_t calculatePaddingSize(std::uint32_t unpaddedSize)
{
    return calculatePaddedSize(unpaddedSize) - unpaddedSize;
}
```

# DPC File

```cpp
struct DPCFile
{
    PrimaryHeader primaryHeader;
    Unit units[unitCount];
// The following fields do not exist in every file
// A relational table exists if and only if there is at least one resource bellow it
    RelationalTable relationalTable;
    Resource resources[relationalTable.resourcesCRC32s.count];
};
```

# Primary Header

```cpp
struct PrimaryHeader
{
    char versionString[256];
        // Human readable version information
        // Values used in FUEL:
        //   * "v1.381.67.09 - Asobo Studio - Internal Cross Technology"
        //   * "v1.381.66.09 - Asobo Studio - Internal Cross Technology"
        //   * "v1.381.65.09 - Asobo Studio - Internal Cross Technology"
        //   * "v1.381.64.09 - Asobo Studio - Internal Cross Technology"
        //   * "v1.379.60.09 - Asobo Studio - Internal Cross Technology"
        //   * "v1.325.50.07 - Asobo Studio - Internal Cross Technology"
        //   * "v1.220.50.07 - Asobo Studio - Internal Cross Technology"
    std::uint32_t isNotRTC;
        // 1 if the DPC file is not located in the RTC directory
        // 0 if the DPC file is located in the RTC directory
    std::uint32_t unitCount;
        // Number of units in the DPC file
    std::uint32_t unitWorkingBufferCapacity;
        // Used as the capacity of an internal byte vector for BigFileLoader_Z
        // A heap allocated buffer of size unitWorkingBufferCapacity is used to load sections of unit files to be operated on as well as other temporary structures
        // This is effectively the padded size of the largest work object in any unit
        // Must be a multiple of 2048
        // Equals 0 when there are no units
    std::uint32_t resourceWorkingBufferCapacity;
        // Used as the capacity of an internal byte vector for BigFileLoader_Z
        // A heap allocated buffer of size resourceWorkingBufferCapacity is used to load resources to be operated on
        // This is effectively the padded size of the largest work object in the relational table and resources
        // Must be a multiple of 2048
        // Equals 0 when there are no resources
    std::uint32_t paddedSize;
        // Sum of padded sizes specified in the unit descriptions
        // sizeof(PrimaryHeader) + paddedSize will be the starting address of the relational table
    std::uint32_t versionPatch;
        // Corresponds to the patch version in the version string
        // versionPatch values and the corresponding versionString values:
        //   * 272
        //      * "v1.381.67.09 - Asobo Studio - Internal Cross Technology"
        //      * "v1.381.66.09 - Asobo Studio - Internal Cross Technology"
        //   * 271
        //      * "v1.381.65.09 - Asobo Studio - Internal Cross Technology"
        //      * "v1.381.64.09 - Asobo Studio - Internal Cross Technology"
        //   * 269
        //      * "v1.379.60.09 - Asobo Studio - Internal Cross Technology"
        //   * 262
        //      * "v1.325.50.07 - Asobo Studio - Internal Cross Technology"
        //      * "v1.220.50.07 - Asobo Studio - Internal Cross Technology"
    std::uint32_t versionMinor;
        // Corresponds to the minor version in the version string
        // versionMinor values and the corresponding versionString values:
        //   * 380
        //      * "v1.381.67.09 - Asobo Studio - Internal Cross Technology"
        //      * "v1.381.66.09 - Asobo Studio - Internal Cross Technology"
        //      * "v1.381.65.09 - Asobo Studio - Internal Cross Technology"
        //      * "v1.381.64.09 - Asobo Studio - Internal Cross Technology"
        //      * "v1.379.60.09 - Asobo Studio - Internal Cross Technology"
        //   * 326
        //      * "v1.325.50.07 - Asobo Studio - Internal Cross Technology"
        //   * 221
        //      * "v1.220.50.07 - Asobo Studio - Internal Cross Technology"
    UnitDescription unitDescriptions[64];
        // Array of UnitDescriptions
        // Only the first unitCount number of unit descriptions are populated with information
        // The remaining descriptions are filled with null bytes
    std::uint32_t zero;
        // Always 0
        // Used to pad the next field to a multiple of 16
    std::uint32_t relationalTablePaddedSize;
        // relationalTablePaddedSize << 0xB is the size of the relational table
        // Equals 0 when there is no relational table
    std::uint32_t relationalTableOffset;
        // relationalTableOffset << 0xB is the offset from the beginning of the file to the beginning of the relational table
        // Always equals primaryHeader.paddedSize + sizeof(PrimaryHeader) when there is a relational table
        // Equals 0 when there is no relational table
    std::uint32_t relationalTableUnused0;
        // Always equals relationalTableUnused1
        // Equals 0 when there is no relational table
    std::uint32_t relationalTableUnused1;
        // Always equals relationalTableUnused0
        // Equals 0 when there is no relational table
    std::uint32_t relationalTableUnused2;
        // If this value is larger than some unknown existing value some unknown internal buffer is resized to relationalTableUnused2 << 12 bytes
        // The internal buffer is never used
        // Equals 0 when there is no relational table
    std::uint32_t incrediBuilderUnused0;
        // 0xFFFFFFFF if there are no resources in the units or resource section
    std::uint32_t incrediBuilderUnused1;
        // 0xFFFFFFFF if there are no resources in the units or resource section
    std::uint32_t incrediBuilderUnused2;
        // 0xFFFFFFFF if there are no resources in the units or resource section
    char incrediBuilderString[128];
        // Filled with 0xFF if there are no resources in the units or resource section
        // Irrelevant to decoding the DPC format
        // All variables prefixed by incrediBuilder may safely be filled with null bytes
    std::uint8_t padding[64];
        // 64 0xFF bytes
};
```

# Unit Description

```cpp
struct UnitDescription
{
    std::uint32_t unitType;
        // Unused
        // Values used in FUEL:
        //   * 0
        //   * 144
        //   * 146
        //   * 211
        //   * 249
        //   * 252
        //   * 253
    std::uint32_t resourceCount;
        // Rumber of resources in the resource array
    std::uint32_t paddedSize;
        // Size of the unit data including padding
    std::uint32_t dataSize;
        // Size of the unit data excluding padding
    std::uint32_t workingBufferOffset;
        // Offset from the beginning of the working buffer to the space this unit owns
        // Always divisible by 2048
        // More research is needed to determine the process of calculating this value
        // Most likely the sum of the sizes of previous units space
        // Size of space is a function of the unit size and resources referenced in the unit from the relational table
        // A max function is probably used to determine how big it needs to be for the biggest working object
    std::uint32_t crc32;
        // CRC32 hash of the name of the first resource in the unit
};
```

# Unit

```cpp
struct Unit
{
    UnitResource unitResources[resourceCount];
    std::uint8_t padding[paddedSize - dataSize];
};
```

# Unit Resource

```cpp
struct UnitResource
{
    ResourceHeader resourceHeader;
    std::uint8_t data[dataSize];
};
```

# Resource Header

```cpp
struct ResourceHeader
{
    std::uint32_t dataSize;
        // Size of the resource in the file excluding padding
    std::uint32_t classObjectSize;
        // Size of the class object data from the beginning of the data
        // Offset from the beginning of the data to the beginning of the resource data
        // Always 0 in non-unit resources
    std::uint32_t decompressedSize;
        // Size of the resource data after decompression
        // Equal to 0 when resource data is stored in the resource section
    std::uint32_t compressedSize;
        // Size of the compressed resource data
        // Equal to dataSize when data is LZ compressed
        // Equal to 0 when data is not LZ compressed
    std::uint32_t classCRC32;
        // CRC32 value of the class name
        // See the appendix CRC32 Reverse Lookup table
    std::uint32_t crc32;
        // CRC32 hash of the resource name string
};
```

# RelationalTable

```cpp
struct RelationalTable
{
    RelationalTableHeader relationalTableHeader;
    PascalArray<std::uint32_t> resourcesCRC32s;
        // Index in crc32s of the CRC32 hash of the resource at the current index
        // Not unique from 0 to count-1
        // Same size as resource array
    PascalArray<std::uint32_t> crc32s;
        // Array of the CRC32 values of the resource name strings
    PascalArray<std::uint32_t> referenceCounts;
        // Number of times the CRC32 hash at the same index in crc32s is referenced in the resources section
    PascalArray<std::uint32_t> resourcePaddedSize;
        // resourcePaddedSize << 0xB is the padded size of the resource
    PascalArray<std::uint32_t> unknown4;
        // Each value is unique between 1 and count inclusive
        // Values of 0 are skipped in processing
        // 1 is subtracted from the value and used as an index in unknown5
    PascalArray<RelationalTableUnknownStrcuture> unknown5;
        // Values are loaded into these structs at runtime

        // unknown[1-5] are all the same length which could indicate a SOA structure
        // The size of unknown[1-5] is the count of unique crc32s in the resources section
    RelationalTableUnknownStrcuture terminal;
        // The value fields are always 0
    std::uint8_t padding[relationalTablePaddedSize - sizeof(/* other fields */)];
};
```

# Relational Table Header

```cpp
struct RelationalTableHeader
{
    std::uint32_t unused0;
        // Always 524288
        // Must be a multiple of 2048
    std::uint32_t unused1;
        // Always 2048
        // Could be related to the address of the first unit
    std::uint32_t unused2;
        // No idea
};
```

# Pascal Array

```cpp
struct PascalArray<T>
{
    std::uint32_t count;
        // The number of values in the array
    T data[count];
        // The array
};
```
# Relational Table Unknown Strcuture

```cpp
struct RelationalTableUnknownStrcuture
{
    std::uint32_t unknown0;
    std::uint32_t unknown1;
    std::uint32_t unknown2;
        // Corresponds to an index of unknown0 in relational table
    std::uint32_t unknown3;
    std::uint32_t placeholder0;
        // Always 0xFFFFFFFF
        // Overwritten at runtime by a value loaded from another part of the file
    std::uint32_t placeholder1;
        // Always 0xFFFFFFFF
        // Overwritten at runtime by a value loaded from another part of the file
    std::uint32_t placeholder2;
        // Always 0xFFFFFFFF
        // Overwritten at runtime by a value loaded from another part of the file
};
```

# Resource

```cpp
struct Resource
{
    ResourceHeader resourceHeader;
    std::uint8_t data[dataSize];
    std::uint8_t padding[calculatePaddingSize(sizeof(ResourceHeader) + dataSize)];
};
```

# Classes

There are many classes referenced by classCRC32 values. Some of them are specified bellow.

## Mesh_Z

## MeshData_Z

## Node_Z

## Bitmap_Z

# Resource Formats

## Textures

Texture resources are stored as DXT1 and DXT5 format DDS files with full mipmap usage. The standard DDS header is not included.

## Models

Models are stored as TMESH files which can be viewed using the Model Researcher software. A more fleshed out description of this format will be added once the DPC files can be unpacked and retain structural information.
