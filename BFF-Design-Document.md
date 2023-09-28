# BFF

An opinionated BigFile tool.

# Philosophy

In general, the tool should be more forgiving than its predecessor. Prefer warnings to errors, don't give up extracting a BigFile due to one bad object, etc... It should be more performant, read/write from/to files less, use buffered readers/writers, allocate less memory, allow the choice of BSON, etc...

Folder names should be whatever the user wants, store the object name in the `object.json` file. Name files should allow signed/unsigned/hexadecimal hashes, the format can be declared with a pragma or a command-line option. Asobo's signed format should be the default.

The LZRS compression should be considered an implementation detail and there is no reason to allow still-compressed data to be dumped.

Ideally, we should also hide the raw binary data but we might need to save that to speed up processing.

All of the core functionality should be implemented in a library separate from the CLI or GUI.

# ✓ Nightly Builds

Nightly builds should be available. Regularly tested against BFs from every game.

# Perfect mode

`--perfect`. Store extra info for byte-for-byte recreation.

# Try Your Best Mode

Try every available object parser and use the first success. Only an error if all fail. Some way to evaluate a BigFile to see if an existing object form works for all objects of that type in the BigFile.

# Export Strategy

choose binary, JSON, or rich and it will try to do the one you selected or fall back to a more basic one if that fails.

### Binary

The decompressed/depooled object from the BigFile without any post-processing.

### JSON

A single JSON object representing the object

### Rich

Common file formats representing the object. May be multiple files.

# Directory Structure

```plaintext
USA1.DPC.d
|- manifest.json
|- objects
   |- whatever_name_you_want.UserDefine_Z.d
   |  |- object.json
   |  |- data.txt
   |- whatever_name_i_want.Mesh_Z.d
      |- object.json
```

You can name the folders whatever you want since the `object.json` file has the object name.

# Shadow Types

A lowest common denominator representation of all the versions of each class. This is what gets serialized/deserialized to/from JSON. Should improve compatibility between tools for each game. Some features are only available in certain versions, if an unavailable feature is used then there should be a serialization warning. Maybe multiple shadow types per object type since some objects change a lot between versions.

# Timestamping

If the tool is too slow on large BigFiles we could keep track of the edit times of the processed data and only re-build them into class objects if they have been touched.

# GUI

If you can do it with the CLI or by editing the manifest you should be able to do it with the GUI.

# CLI

Should infer endianness/platform from the file extension. Should infer which backend to use from the version number in the BigFile.

## Subcommands

### Extract

#### Options

##### Version Number Override

Version number to treat the BigFile as having.

##### Endianness Override

##### Platform Override

##### Raw

Dump only the raw class data and not the processed data.

##### Names File

A name file to automatically annotate the objects with.

### Create

##### Version Number Override

Version number to treat the BigFile as having when building objects.

##### Version String Override

Should also be able to pick a separate number to write to the file.

##### IncrediBuilder String Override

##### Endianness Override

##### Platform Override

##### Raw

Use the raw class data instead of re-packing the processed data.

# ✓ Types

## ✓ BigFile

Version agnostic BigFile interface

## ✓ Binary Structures

A library of frequently seen structures shared between many classes.

- [x] Name_Z

Representable by a `String` or `u32`.

- [x] FixedVec

Fixed length array

- [x] Rect

- [x] Color

- [x] Sphere_Z

- [x] RangeBeginEnd

- [x] RangeBeginSize

- [x] DynArray_Z

- [x] PascalString

- [x] PascalStringNULL

- [x] FixedStringNULL

- [x] NumeratorFloat

Divides the backing type by a fixed value.

- [x] SignedNormalFloat

Like in the mesh vertices normals/tangents. This will normalize the number between -1 and 1 inclusive.

- [x] Option

- [x] Map_Z
