On startup the game will look for the file `%appdata%/FUEL/FUEL/config.opt` with the format described below. If this file exists, then the values in the struct will take precedence over the [values in the registry](https://github.com/widberg/fmtk/wiki/Registry). It is important to note that this file is not created by the game and this legacy method of configuration appears to be deprecated in FUEL as indicated by the string `"From now on, Zouna Editor Preferences\n will be saved in the registries."`. The `config.opt` file from Up matches this format and can be used in FUEL.

```cpp
//------------------------------------------------
//--- 010 Editor v11.0.1 Binary Template
//------------------------------------------------

struct config_opt
{
    uint32 Version;
    uint32 VideoMode;
    uint32 VideoResolution;
    uint32 VideoAdapter;
    uint32 VideoMultisample;
    uint32 VideoAnisotropic;
    uint32 VideoHDRI;
    uint32 VideoTextureQuality;
    uint32 VideoTextureFiltering;
    uint32 InvertYAxis;
    uint32 MouseSensitivity;
    uint32 PadsSensitivity;
    uint32 NbPlayer;
    uint32 UserLanguageID;
};
```
