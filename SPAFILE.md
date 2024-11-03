The [SPAFILE](https://free60.org/System-Software/Formats/SPA/) is a resource in the executable with information pertinent to Games for Windows Live (see [XLive](XLive)). It can be extracted with [spaday](https://github.com/widberg/spaday), the README.md for the project has instructions and further information about the specifics of the format. The XML tag `GameConfigProject ` in the embedded `434D082F.original.xlast` file has some interesting information.

```xml
<GameConfigProject clsid="{77E1A64F-5837-489B-AF8E-E4BA0FDACE7D}" name="Offroad" titleName="FUEL™" multiplayer="false" projectVersion="1.00.0229.0" titleId="0x434D082F" titleType="1" schemaVersion="1.05.0000.0">
```

The text `Offroad` refers to the game's development name [Grand Raid Offroad](Alternative-Names#grand-raid-offroad). It is also interesting that the multiplayer attribute is `false` when the game has multiplayer. Title type `1` is a full release, not a system, demo, or download title.