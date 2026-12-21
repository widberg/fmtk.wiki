This is a list of every free tool I have ever used while reverse engineering Zouna games. I like some of them more than others but they have all been useful.

## Tools for general use

* [Noesis](http://richwhitehouse.com/index.php?content=inc_projects.php&showproject=91) - Scriptable file visualizer, exporter, and importer
* [Ghidra](https://ghidra-sre.org/) - Disasembler and decompiler
* [Cutter](https://cutter.re/) - Disasembler and decompiler
* [CyberChef](https://gchq.github.io/CyberChef/) - Online scriptable data manipulator
* [010 Editor](https://www.sweetscape.com/010editor/) - Scriptable hex editor
* [ImHex](https://github.com/WerWolv/ImHex) - Scriptable hex editor and data visualizer
* [QuickBMS](http://aluigi.altervista.org/quickbms.htm) - Scriptable data manipulator
* [3D Model Researcher](http://mr.game-viewer.org/) - Find and visualize 3D mesh data in files
* [Windows Sysinternals Strings](https://docs.microsoft.com/en-us/sysinternals/downloads/strings) - Find and filter strings in files
* [findstr](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/findstr) - Find and filter strings in files
* [Signsrch](http://aluigi.altervista.org/mytoolz.htm#signsrch) - Find and identify common byte patterns in files
  - [signsrch.sig](https://gist.github.com/widberg/e362bb3897396d83c4440bdfbaddfd01#file-signsrch-sig) - My personal `signsrch.sig` with a few extra signatures
* [Kuriimu2](https://github.com/FanTranslatorsInternational/Kuriimu2) - General-purpose game translation project manager and toolkit for authors of fan translations and game mods, it has a great raw image viewer
* [ReClassEx](https://github.com/ajkhoury/ReClassEx) - Structure editor
* [Detect It Easy](https://github.com/horsicq/Detect-It-Easy) - Detect file types and what tools were used to build them
* [Hobbits](https://github.com/Mahlet-Inc/hobbits) - Scriptable hex editor and data visualizer
* [Sandboxie Plus](https://sandboxie-plus.com/) - Run sketchy shit safely
* [Beyond Compare](https://www.scootersoftware.com/) - Compare lots of files. It's good to see what changed on discs between regions/versions
* [binwalk](https://github.com/ReFirmLabs/binwalk) - Find common file types in large files
* [Useful Forks](https://useful-forks.github.io/) - Find forks of GitHub projects that have had work done on them
* [decomp-toolkit](https://github.com/encounter/decomp-toolkit) - General-purpose decompilation tools mostly for Nintendo consoles
* [find-compressed-data.py](https://gist.github.com/nstarke/f23b018c4e0fd4c8f8ca1cd67dc2b61c#file-find-compressed-data-py) - Tries a bunch of compression algorithms on a file at different offsets
* [float.exposed](https://float.exposed) - Website that breaks down half, bfloat, float, and double values in an easy-to-view way
* [Universal Extractor 2 (UniExtract2)](https://github.com/Bioruebe/UniExtract2) - A tool designed to extract files from any extractable archive
* [somewes Frame Count](https://somewes.com/frame-count/) - Video frame counter/timer
* [HTTP Downloader](https://github.com/erickutcher/httpdownloader) - Decent download manager
* [7zip](https://www.7-zip.org/) - Extractor for many container formats
  - [Iso7z](https://www.tc4shell.com/en/7zip/iso7z/) - 7-Zip with Iso7z can quickly extract files from a disc image without mounting it

## Tools for PC games

* [Luke Stackwalker](http://lukestackwalker.sourceforge.net/) - Capture stack traces and sort by time spent
* [x64dbg](https://x64dbg.com/#start) - x86/x64 debugger
* [apitrace](https://apitrace.github.io/) - Trace graphics API calls
* [Ninja Ripper](https://gamebanana.com/tools/5638) - Extract mesh and texture data from a running game
* [Dependencies](https://github.com/lucasg/Dependencies) - View a tree of dll imports; better version of [Dependency Walker](http://www.dependencywalker.com/)
* [Process Monitor](https://docs.microsoft.com/en-us/sysinternals/downloads/procmon) - Trace Windows API calls
* [ScyllaHide](https://github.com/x64dbg/ScyllaHide) - Evade anti-debug
* [Frida](https://github.com/frida/frida) - Scriptable debugger and instrumentation
* [RenderDoc](https://renderdoc.org/) - Debug graphics libraries
* [Resource Hacker](http://www.angusj.com/resourcehacker/) - View and edit embedded resources in PE files
* [Rivatuner Statistics Server](https://www.guru3d.com/files-details/rtss-rivatuner-statistics-server-download.html) - Set framerate cap
* [ret-sync](https://github.com/bootleg/ret-sync) - Sync reverse engineering tools
* [VMPDump](https://github.com/0xnobody/vmpdump) - VMP devirtualizer
* [OllyDbg](https://www.ollydbg.de/) - x86 Debugger
* [ODbgScript](http://odbgscript.sourceforge.net/) - Scripting plugin for OllyDebug
* [VMProtect 2.0x Unpacker v1.0.txt](https://github.com/ThomasThelen/OllyDbg-Scripts/blob/master/VMProtect/VMProtect%202.0x%20Unpacker%20v1.0.txt) - OllyDbg script to devirtualize running VMP process
* [Process Dump](http://split-code.com/processdump.html) - Dump running process as PEs to disk
* [Offbreak](https://aluigi.altervista.org/mytoolz.htm#offbreak) - Tool for debugging file access
* [Steamless](https://github.com/atom0s/Steamless) - Steamless is a DRM remover of the SteamStub variants
* [ReClass.NET](https://github.com/ReClassNET/ReClass.NET) - Formatted memory viewer
* [richprint](https://github.com/dishather/richprint) - View PE RichHeader, which contains a list of Microsoft tools used to build the binary
* [PEAnatomist](https://rammerlabs.alidml.ru/en/peanatomist.html) - View PE/COFF file data
* [objconv](https://www.agner.org/optimize/#objconv) - COFF/PE, OMF, ELF, and Mach-O manipulator
* [pdbdownload](https://github.com/p0dalirius/pdbdownload) - Download PDB files from the Microsoft Symbol Server easily
* [Curtain](https://github.com/DaZombieKiller/Curtain/) - RTTI dumper
* [cxkes.me](https://www.cxkes.me/) - GFWL/Xbox Live XUID Lookup

## Tools for Mac games

* [HFSExplorer](https://www.catacombae.org/hfsexplorer/) - Extract Mac partition of game discs

## Tools for GameCube games

* [gcit](https://gbatemp.net/download/gamecube-iso-tool.33956/) - Extract and create GameCube disk images
* [Ghidra GameCube Loader](https://github.com/Cuyler36/Ghidra-GameCube-Loader) - Ghidra plugin for working with GameCube executables
* [ghidra-gekko-broadway-lang](https://github.com/aldelaro5/ghidra-gekko-broadway-lang) - Ghidra plugin for the GameCube ISA

## Tools for Wii games

* [NKit + Wii Partitions](https://vimm.net/vault/?p=nkit) - Partitions needed to extract Wii disk images
* [wit](https://wit.wiimm.de/wit/) - Extract and create Wii disk images
* [Ghidra GameCube Loader](https://github.com/Cuyler36/Ghidra-GameCube-Loader) - Ghidra plugin for working with GameCube executables
* [ghidra-gekko-broadway-lang](https://github.com/aldelaro5/ghidra-gekko-broadway-lang) - Ghidra plugin for the GameCube ISA

## Tools for PlayStation/PlayStation 2/PlayStation 3/PlayStation Portable games

* [7zip](https://www.7-zip.org/) or any tool capable of opening ISO files - Extract and create PlayStation disk images
* [ghidra_psx_ldr](https://github.com/lab313ru/ghidra_psx_ldr) - Ghidra plugin for working with PlayStation executables
* [ps2iconsys](https://github.com/ticky/ps2iconsys) - Extract COPYICON.ICO, LISTICON.ICO, and DELICON.ICO files for PS2 memory cards
* [ps2mc-browser](https://github.com/caol64/ps2mc-browser) - Browse PS2 memory cards

## Tools for Xbox 360 games

* [Xbox 360 Image Browser](https://digiex.net/threads/xbox-360-image-browser-2-9-0-350-xiso-browser-and-extractor.3136/) - Extract and create Xbox 360 disk images
* [extract-xiso](https://github.com/XboxDev/extract-xiso) - Extract and create Xbox disk images
* [XEXLoaderWV](https://github.com/zeroKilo/XEXLoaderWV) - Ghidra plugin for working with Xbox executables
* [XEXTool](https://digiex.net/threads/xextool-6-3-download.9523/) - Tool for printing data about a .xex file
* [cxkes.me](https://www.cxkes.me/) - GFWL/Xbox Live XUID Lookup

## Databases

* [MagNumDB](https://www.magnumdb.com/) - Magic number database
* [The On-Line Encyclopedia of Integer Sequences® (OEIS®)](https://oeis.org/) - Easily searchable list of numbers
* [debugging.games](http://debugging.games) - Debug symbols for lots of games