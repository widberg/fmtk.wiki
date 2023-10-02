# BFF

# Perfect mode

`--perfect`. Store extra info for byte-for-byte recreation.

# Try Your Best Mode

Try every available object parser and use the first success. Only an error if all fail. Some way to evaluate a BigFile to see if an existing object form works for all objects of that type in the BigFile.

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

# CLI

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

##### Platform Override
