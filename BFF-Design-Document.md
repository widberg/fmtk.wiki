# Shadow Types

A lowest common denominator representation of all the versions of each class. This is what gets serialized/deserialized to/from JSON. Should improve compatibility between tools for each game. Some features are only available in certain versions, if an unavailable feature is used then there should be a serialization warning/error.

# CLI

Should infer endianness from the file extension. Should infer which backend to use from the version number in the BigFile.

## Subcommands

### Extract

#### Options

##### Version Number Override

##### Endianness Override

### Create

##### Version Number Override

##### Endianness Override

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

### NormalFloat

Like in the mesh vertices normals/tangents. For unsigned backing types, this will normalize the number between 0 and 1 inclusive. For signed backing types, this will normalize the number between -1 and 1 inclusive.
