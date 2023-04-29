# Philosophy

In general, the tool should be more forgiving than its predecessor. Prefer warnings to errors, don't give up extracting a BigFile due to one bad object, etc... It should be more performant, read/write from/to files less, use buffered readers/writers, allocate less memory, allow the choice of BSON, etc...

The CRC-32 representation of names in file names should be in fixed-width hexadecimal numbers. Name files should allow signed/unsigned/hexadecimal hashes, the format can be declared with a pragma or a command-line option. Asobo's signed format should be the default.

# Shadow Types

A lowest common denominator representation of all the versions of each class. This is what gets serialized/deserialized to/from JSON. Should improve compatibility between tools for each game. Some features are only available in certain versions, if an unavailable feature is used then there should be a serialization warning/error.

# CLI

Should infer endianness from the file extension. Should infer which backend to use from the version number in the BigFile.

## Subcommands

### Extract

#### Options

##### Version Number Override

##### Endianness Override

##### Unpack

Unpack the objects into JSON/BSON and associated data files (DDS for Bitmap_Z, bin for Binary_Z, txt for Userdefine_Z, etc...)

##### Names File

A name file to automatically annotate the objects with.

### Create

##### Version Number Override

##### Endianness Override

##### Pack

Pack the objects into the class format from the unpacked files before writing to the BigFile.

# Types

## BigFile

Version agnostic BigFile interface

## Binary Structures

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
