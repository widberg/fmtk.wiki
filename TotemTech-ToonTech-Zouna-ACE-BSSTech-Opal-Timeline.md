This page contains a list of known games that use the Zouna game engine in chronological order. It was put together using original research by [Zouna Underground Discord](https://discord.gg/CQgMNbYeUR) community members.

# Brief History

Zouna, also known as TotemTech (the name of the entire software suite), ToonTech (nickname given to the engine by BigSky Interactive), Asobo Conception Engine (the name of Asobo Studio's version of the engine used mainly in marketing around the late 2000s, but is also used as the official name of the engine as of the 2020s), BSSTech (the name of Black Sheep Studio's version of the engine), or Opal (the name of Ubisoft Montreal's version of the engine) is a game engine that Kalisto Entertainment originally developed for the cancelled Sega Dreamcast and later PlayStation 2 game Totem. After the game's cancellation, the engine was deemed quality enough to be reused for other projects.

A few years later, Kalisto Entertainment shut down, and several of the Zouna-based projects ended up being finished in 2002 and 2003 by other game companies, with direct involvement of former Kalisto developers. Afterwards, however, several game companies ended up keeping Zouna for further game development. These companies were: Asobo Studio (which still uses Zouna to this day), Black Sheep Studio (which stopped using Zouna in favor of Unity and Unreal in the 2010s), and Ubisoft Montreal (which sporadically used it for a few game releases).

It can be argued that Asobo Studio's games are the most memorable of these to many people, with part of what brings the interest being that Asobo has made various sorts of games with Zouna, ranging from movie licensed games, to the ambitious and experimental driving game FUEL, and more recently the Plague Tale series and the newest entries in the Microsoft Flight Simulator series. Others have expressed interest in BigSky Interactive's Nickelodeon licensed games or Ubisoft Montreal's now shut-down multiplayer game The Mighty Quest for Epic Loot.

## Further Information

* [Hacker News: speps - "Regarding A Plague Tale..."](https://news.ycombinator.com/item?id=22966499)
* [Nicolas Bécavin - CV (Wayback Machine)](https://web.archive.org/web/20231002190703/https://nbecavin.pagesperso-orange.fr/CV/CvFr.html)
* [Muad Dib - Productions](http://www.muad.com/arrakeen.mult/production_uk.html)

# Timeline

Not every platform for every game uses Zouna, but at least one platform for each game does.

Instead of putting [bff](https://github.com/widberg/bff) as a bullet point under every game, I will mention here that it works with file formats from every game. Also, instead of linking to every piece of documentation or file format pattern, I will say that [ImZouna](https://github.com/widberg/ImZouna), [the Chum World wiki](https://github.com/Jellonator/chum-world/wiki), and [zouna-templates-docs](https://github.com/0x5abe/zouna-templates-docs) have many formats documented for many games. See the [Reverse Engineering Tools page](Reverse-Engineering-Tools) for a list of tools for PC, GameCube, Wii, PlayStation, PlayStation 2, PlayStation 3, PlayStation Portable, and Xbox 360 games.

See also the [Zouna BigFile Format Timeline](Zouna-BigFile-Format-Timeline) for a visual representation.

## 2002

* Jimmy Neutron: Boy Genius - BigSky
  - Only PS2/GCN use Zouna
  - PlayStation 2 version has debug symbols (`SYMBOL.MAP/JIMMYM~1.ELF`), local variables, and structures with file names in DWARF extractable with [decomp-toolkit](https://github.com/encounter/decomp-toolkit) `dwarf dump` subcommand
  - GameCube version has some C++ headers with enums
  - GameCube and PlayStation 2 versions have names
  - Prototype build (PS2) is available
  - [Chum World](https://github.com/Jellonator/chum-world)
* SpongeBob SquarePants: Revenge of the Flying Dutchman - BigSky
  - Only PS2/GCN use Zouna
  - PlayStation 2 Prototype version has debug symbols
  - GameCube version has some C++ headers with enums
  - GameCube and PlayStation 2 versions have names
  - [Chum World](https://github.com/Jellonator/chum-world)
* Spirits & Spells (Castleween) (Mahou no Pumpkin) - Wanadoo
  - Only PS2/GCN use Zouna
  - PS2/GCN versions have names

## 2003

* Super Farm - Asobo
  - PC (Microsoft Store) version has names and layouts

## 2004

* Sitting Ducks - Asobo
  - Only PS2/PC use Zouna
  - [atk](https://github.com/widberg/atk)
  - [DuckHax-CLI](https://github.com/chebureki/DuckHax-CLI)
* The Mummy: The Animated Series - Asobo
  - [atk](https://github.com/widberg/atk)
  - [DuckHax-CLI](https://github.com/chebureki/DuckHax-CLI)

## 2005

* CT Special Forces: Fire for Effect (Special Forces: Nemesis Strike) - Asobo
  - [atk](https://github.com/widberg/atk)
  - [ratprotoext](https://github.com/SamuraiOndo/ratprotoext) - Prototype DGC extractor

## 2006

* Garfield: A Tail of Two Kitties (Garfield 2) - Asobo
  - Only PS2/PC use Zouna
  - PC version has names and layouts
  - PC version has pp001.tsc source spreadsheet
  - [atk](https://github.com/widberg/atk)
  - [ratprotoext](https://github.com/SamuraiOndo/ratprotoext) - Prototype DGC extractor
* Championsheep Rally - Black Sheep
  - [Championsheep Rally v1.0 SHEEP EDITOR v0.01](https://www.gamecopyworld.com/games/pc_championsheep_rally.shtml#Championsheep%20Rally%20v1.0%20SHEEP%20EDITOR%20v0.01) (use an ad blocker)
  - [atk](https://github.com/widberg/atk)
  - [csc.1sc](https://gist.github.com/widberg/28b754af89eb7e24ed152c588c2985b4#file-csc-1sc) - `.csc` 010 Editor decryptor/encryptor script

## 2007

* Ratatouille - Asobo
  - Only PC/Mac/Xbox/PS2/GCN/Wii use Zouna
  - GameCube/Wii version has debug symbols
  - GameCube prototype available
    - [ratprotoext](https://github.com/SamuraiOndo/ratprotoext) - Prototype DGC extractor
  - [QuickBMS](https://aluigi.altervista.org/quickbms.htm#others) - Asobo Ratatouille
  - [atk](https://github.com/widberg/atk)
* The Ugly Duckling and Me - Black Sheep
  - [atk](https://github.com/widberg/atk)
  - [csc.1sc](https://gist.github.com/widberg/28b754af89eb7e24ed152c588c2985b4#file-csc-1sc) - `.csc` 010 Editor decryptor/encryptor script
* En Taxi avec Oui-Oui (Noddy Taxi) - Black Sheep
  - [csc.1sc](https://gist.github.com/widberg/28b754af89eb7e24ed152c588c2985b4#file-csc-1sc) - `.csc` 010 Editor decryptor/encryptor script

## 2008

* WALL-E - Asobo
  - Only PC/Mac/PS2/PSP use Zouna
  - Mac version has debug symbols
  - PSP version has names and layouts
  - UK PC version has TrText source spreadsheet
  - [atk](https://github.com/widberg/atk)
* The Magic Roundabout - Black Sheep
  - PC version has names on the disc but the installer doesn't copy them
  - Wii version has debug symbols
  - [atk](https://github.com/widberg/atk)
  - [csc.1sc](https://gist.github.com/widberg/28b754af89eb7e24ed152c588c2985b4#file-csc-1sc) - `.csc` 010 Editor decryptor/encryptor script
* Shaun White Snowboarding/Shaun White Snowboarding: Road Trip - Ubisoft Montreal
  - Only PS2/PSP/Wii use Zouna
  - PS2/PSP version has names
  - [Wii prototype available](https://archive.org/details/ShaunWhiteSnowboardingRoadTripPrototype)
  - [fat_lin.bms](https://gist.github.com/widberg/ce89e61d2020f30a622e30de4dfa9b2d#file-fat_lin-bms) - `.FAT` and `.LIN` QuickBMS extractor script
* Warning: Code De La Route - Black Sheep
  - Only Wii uses Zouna
  - Has names
  - Has debug symbols

## 2009

* FUEL - Asobo
  - Press Release Xbox 360 build exists and has a .xdb but it only has system symbols
  - [April 1, 2009 XBox 360 prototype is available](https://archive.org/details/FuelApr12009prototype)
  - [fmtk](https://github.com/widberg/fmtk)
  - [atk](https://github.com/widberg/atk)
* Up - Asobo
  - Only PC/Mac/PS2/PSP use Zouna
  - [atk](https://github.com/widberg/atk)
* Shaun White Snowboarding: World Stage - Ubisoft Montreal

## 2010

* Toy Story 3 - Asobo
  - Only PS2/PSP use Zouna
* Racket Sports/Racquet Sports/Racket Sports Party - Asobo
* Happy Neuron Academy - Black Sheep
  - [csc.1sc](https://gist.github.com/widberg/28b754af89eb7e24ed152c588c2985b4#file-csc-1sc) - `.csc` 010 Editor decryptor/encryptor script

## 2012

* Kinect Rush: A Disney-Pixar Adventure - Asobo
  - PC version has names and layouts
  - PC version has pp001.tsc and Curves.tsc source spreadsheets

## 2014

* Monopoly Plus/Monopoly Deal/Monopoly for Nintendo Switch - Asobo
  - Steam version has Monopoly.map with symbols
  - PC, Xbox 360, PS4, and Switch versions have names and layouts
  - Xbox 360 version has pp001.tsc source spreadsheet
  - Prototype build (Xbox 360) is available and has a .xdb but it only has system symbols

## 2015

* The Mighty Quest for Epic Loot - Ubisoft Montreal
  - Only PC uses Zouna
  - Enitalp said he did the port for PS3, PS4, Xbox 360, and Xbox One but it never shipped
  - [The Mighty Quest for Epic Loot Offline Build Instructions](https://gist.github.com/widberg/daf01e950a7f16836dc6756ddff769a5#file-the-mighty-quest-for-epic-loot-offline-build-instructions-md) - Instructions for building a patch to "play" the game offline

## 2016

* Young Conker - Asobo
  - HoloLens (Microsoft Store) version has names and layouts
  - HoloLens (Microsoft Store) version has pp001.tsc and Curves.tsc source spreadsheets
* Fragments - Asobo
  - HoloLens (Microsoft Store) version has names and layouts
  - HoloLens (Microsoft Store) version has pp001.tsc and Curves.tsc source spreadsheets

## 2019

* A Plague Tale: Innocence - Asobo
  - [A Plague Tale: Innocence Tool](https://web.archive.org/web/20231012082244/https://forum.xentax.com/viewtopic.php?t=20481) - source code lost :(
  - [atk](https://github.com/widberg/atk)
  - [APT_DPC_Tool](https://github.com/amrshaheen61/APT_DPC_Tool) - A Plague Tale: Innocence/Requiem DPC tool
  - [Wwise-Unpacker-Revamped](https://codeberg.org/VIPLightning/Wwise-Unpacker-Revamped)
  - [WWISER UTILS](https://github.com/bnnm/wwiser-utils)
  - [MHWS Sound Tool](https://github.com/MrIkso/mhws-sound-tool)
  - [W.A.F-A-Plague-Tale](https://github.com/Sycorax456/W.A.F-A-Plague-Tale)

## 2020

* Microsoft Flight Simulator - Asobo
  - [FSDeveloper Forum](https://fsdeveloper.com/forum/)

## 2022

* A Plague Tale: Requiem - Asobo
  - [APT_DPC_Tool](https://github.com/amrshaheen61/APT_DPC_Tool) - A Plague Tale: Innocence/Requiem DPC tool
  - [Wwise-Unpacker-Revamped](https://codeberg.org/VIPLightning/Wwise-Unpacker-Revamped)
  - [WWISER UTILS](https://github.com/bnnm/wwiser-utils)
  - [MHWS Sound Tool](https://github.com/MrIkso/mhws-sound-tool)
  - [W.A.F-A-Plague-Tale](https://github.com/Sycorax456/W.A.F-A-Plague-Tale)

## 2024

* Microsoft Flight Simulator 2024 - Asobo
  - [FSDeveloper Forum](https://fsdeveloper.com/forum/)

## Lost or Cancelled Games That Are Confirmed to Use Zouna
* Totem - Kalisto
  - [The Story of Totem: How a Cancelled Dreamcast Game Became Flight Simulator 2020](https://www.youtube.com/watch?v=OhZpn6ui2c4)
  - [Sega Dreamcast Info - Totem and Alpha](https://www.sega-dreamcast-info-games-preservation.com/en/totem-alpha-dreamcast-unreleased-game-kalisto)
  - [Anton Desmazeau - Video Games](http://antonweb.free.fr/games.htm)
* Fury of the Furries 3D - Kalisto
  - [Unseen64: Fury of the Furries 3D [PS2 – Cancelled]](https://www.unseen64.net/2020/11/09/fury-furries-3d-ps2-cancelled/)
* Silent Chaos (Dark Earth 2) - Kalisto
  - A demo made by Kalisto for Square
  - [Trailer](https://www.youtube.com/watch?v=6aEdToNfYU8)
* Pif et la course mystérieuse - Black Sheep
  - Canceled PC/PS2 game
  - [Wilfreed Trottet](https://web.archive.org/web/20141105120043/http://www.wilfreed.com/download/WilfreedTrottet_CV.pdf)
* Shaun White 3 - Ubisoft Montreal
  - Canceled Wii U game
* The Last Frontier - Asobo
  - MMO launched by Asobo around 2015. According to anecdotal evidence, it used Zouna. The installer and any files are lost.
  - [Official Website (Wayback Machine)](https://web.archive.org/web/20150622223548/http://exidiumcorp.com:80/)
* Far Cry - Ubisoft Montreal
  - The PSP version was going to use Zouna before it was canceled 3 months in, and the team moved on to Shaun White.
* POST - Asobo
  - Canceled FUEL sequel mentioned in The Heart of A Plague Tale: A Visual Making-Of
