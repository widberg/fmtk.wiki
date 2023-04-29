# BFF

An opinionated BigFile tool.

# Philosophy

In general, the tool should be more forgiving than its predecessor. Prefer warnings to errors, don't give up extracting a BigFile due to one bad object, etc... It should be more performant, read/write from/to files less, use buffered readers/writers, allocate less memory, allow the choice of BSON, etc...

The CRC-32 representation of names in file names should be in fixed-width hexadecimal numbers. Name files should allow signed/unsigned/hexadecimal hashes, the format can be declared with a pragma or a command-line option. Asobo's signed format should be the default.

The expectation should be that nobody cares about what's in the raw binary data. By default, only processed data should be written to disk. There can be an option to dump/load the raw data. If there is no parser for a class then we can dump the raw data regardless.

In the same sense, the LZRS compression should be considered an implementation detail and there is no reason to allow still-compressed data to be dumped.

# Shadow Types

A lowest common denominator representation of all the versions of each class. This is what gets serialized/deserialized to/from JSON. Should improve compatibility between tools for each game. Some features are only available in certain versions, if an unavailable feature is used then there should be a serialization warning.

# Timestamping

If the tool is too slow on large BigFiles we could keep track of the edit times of the processed data and only re-build them into class objects if they have been touched. This would require a cache of the raw binary data breaking the earlier statement.

# GUI

If you can do it with the CLI or by editing the manifest you should be able to do it with the GUI.

# CLI

Should infer endianness from the file extension. Should infer which backend to use from the version number in the BigFile.

## Subcommands

### Extract

#### Options

##### Version Number Override

##### Endianness Override

##### Raw

In addition to the JSON/BSON and associated data files (DDS for Bitmap_Z, bin for Binary_Z, txt for Userdefine_Z, etc...) also dump the raw class data. Perhaps there should also be a "raw only" option that does not export the processed files at all.

##### Names File

A name file to automatically annotate the objects with.

### Create

##### Version Number Override

##### Endianness Override

##### Raw

Use the raw class data instead of re-packing the processed data.

# Types

## BigFile

Version agnostic BigFile interface

## Binary Structures

A library of frequently seen structures shared between many classes.

### Name_Z

Representable by a `String` or `u32`.

### FixedVec

Fixed length array

### Rect

### Color

### Sphere_Z

### RangeBeginEnd

### RangeBeginSize

### DynArray_Z

### PascalString

### PascalStringNULL

### FixedStringNULL

### NumeratorFloat

Divides the backing type by a fixed value.

### SignedNormalFloat

Like in the mesh vertices normals/tangents. This will normalize the number between -1 and 1 inclusive.
