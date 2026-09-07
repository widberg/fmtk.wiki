FUEL has had two known alternative names during development.

# Grand Raid Offroad

* [Grand Raid Offroad Xbox 360 Trailer - Trailer](https://www.youtube.com/watch?v=V_VLy--mkbE)
* [Grand Raid Offroad Trailer 2](https://www.youtube.com/watch?v=G4qokrFPerg)
* [Grand Raid Offroad (Fuel) [X360/PS3/PC - Tech Demo]](https://www.unseen64.net/2009/11/23/grand-raid-offroad-xbox-360-ps3-pc-cancelled/)
* [What happened to... Grand Raid Offroad (2005) - Every PC Rally Game](https://www.youtube.com/watch?v=Z46SQV4nbtc)
* [GameMag.ru: Grand Raid Offroad (X360/PC) production frozen](https://gamemag.ru/news/18948/grand-raid-offroad-x360pc-zamorozhen)
* [Playstation Magazine Issue 13 ( December 2008)](https://archive.org/details/playstation-magazine-issue-13-december-2008/page/38/mode/1up#:~:text=Grand%20Raid%20Offroad)

## Strings

Several strings mention the "Offroad" name in the executable

### Source Code File Paths

Some source code paths referencing the name were compiled into the executable from asserts.

```plaintext
d:\work\offroad\includes\LevelData_G.h
d:\work\offroad\client\..\Client\Includes\ClientGame.h
d:\work\offroad\includes\IADynATVPathFinder.h
```

### Developer Menus

The [right-click/`F1`](https://fmtk.readthedocs.io/en/latest/fueldevelopermenus.html) popup menu references "OffRoad".

```plaintext
OffRoad
OffRoad/Cheats/DebugCamFOV
```

### Program Database

The debug symbols file name is `OffRoadM.pdb`, found using either `dumpbin /PDBPATH:VERBOSE FUEL.exe` or `strings FUEL.exe | grep pdb`. The actual file is sadly not present.

```plaintext
d:\work\OffRoad\OffRoadM.pdb
```

### SPAFILE

The game's [SPAFILE](SPAFILE) contains an embedded `.xlast` XML file which refers to the game as `Offroad`.

```xml
<GameConfigProject clsid="{77E1A64F-5837-489B-AF8E-E4BA0FDACE7D}" name="Offroad" titleName="FUEL™" multiplayer="false" projectVersion="1.00.0229.0" titleId="0x434D082F" titleType="1" schemaVersion="1.05.0000.0">
```

# ATV Outlawed

* [Techshare - Advergames i gry w marketingu #19 - Game Examples](https://www.slideshare.net/nobagames/techshare-v1-4460222#19)
  - A Polish slideshow about advertisements in games with a screenshot labeled "ATV Outlawed" originally embedded in [Techshare - Advergames i gry w marketingu](https://web.archive.org/web/20100728001512/http://www.nobagames.com:80/aktualnosci/techshare-advergames-i-gry-w-marketingu.html)
  - PS3, Xbox 360, Wii, DS, and PC are listed as platforms
  - A target age range of 18-34 years old
  - "Static & Dynamic - Global" advertisements in-game; a reference to FUEL's [IgaCells.tsc](https://github.com/widberg/fmtk/wiki/IgaCells.tsc) In-Game Advertisement system.
  - The game in the screenshot looks closer to FUEL upon release than Grand Raid Offroad in development, indicating that this name was used between Grand Raid Offroad and FUEL
  - ![image32](https://github.com/user-attachments/assets/96a92047-5cf1-435f-8189-77259cef17a9)
* [SQL](SQL)
  - A reference to the name in the game's executable
* [setup.cfg](setup.cfg#bitmap)
  - A reference to the name in `GameSetup.exe`'s `setup.cfg` file
* [SPAFILE](SPAFILE#images)
  - A reference to the name in the game's SPAFILE

## Possible Series of Events

Infamous Zouna Underground community member TwoSpacesSG has theorized a series of events that could have led to this name being used at some point during development. This is pure speculation on his part, but it is fun to imagine things so I'll include it here.

* On the Polish presentation, the two companies present were EA and Ubisoft
* EA has bought the rights to Acclaim's Burnout series, so I wonder if they've also done the same with Acclaim's ATV Quad Power Racing series, and ATV Outlawed was their attempted continuation
* Acclaim releases ATV 1 and 2
* Acclaim cancels ATV 3 due to bankruptcy
* EA buys the rights to the Acclaim ATV series
* EA and Asobo by some combination of events reach an agreement to make ATV 3 (Outlawed) again out of their Grand Raid Offroad game
* For some reason it is canceled
* Asobo goes to publishers once more, finds Codemasters, and reaches an agreement to make it their new IP called FUEL (which did not see continuation)

The connection to Acclaim is further corroborated by the presence of the [In-Game Advertisement](IgaCells.tsc) system.
