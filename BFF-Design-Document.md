# BFF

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

##### Platform Override

### Create

##### Version Number Override

Version number to treat the BigFile as having when building objects.

##### Version String Override

Should also be able to pick a separate number to write to the file.

##### IncrediBuilder String Override

##### Platform Override
