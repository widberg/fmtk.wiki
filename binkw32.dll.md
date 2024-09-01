The `binkw32.dll` that comes with the Steam version of FUEL is from Bink 1.8s (released 2007-01-25) and the binary version is 1.8.19.0.

[Bink Development History](https://www.radgametools.com/bnkhist.htm#:~:text=Changes%20from%201.8r%20to%201.8s%20(01%2D25%2D2007))

```plaintext
D:\SteamLibrary\steamapps\common\FUEL>md5sum binkw32.dll
4321b58a3948a41ef1a6d256f3e06d92 *binkw32.dll

D:\SteamLibrary\steamapps\common\FUEL>sha1sum binkw32.dll
6ffd4e572e362964ce6291195d92edc5c159638d *binkw32.dll

D:\SteamLibrary\steamapps\common\FUEL>sha256sum binkw32.dll
2f33fe1c63f7fadb70a9fb090ea99188a7d85fe4c0d48e9f3493dc84a3caf18f *binkw32.dll

D:\SteamLibrary\steamapps\common\FUEL> sigcheck -nobanner -a binkw32.dll
D:\SteamLibrary\steamapps\common\FUEL\binkw32.dll:
        Verified:       Unsigned
        Link date:      6:44 PM 3/1/2007
        Publisher:      n/a
        Company:        RAD Game Tools, Inc.
        Description:    RAD Video Tools
        Product:        Bink and Smacker
        Prod version:   1.8s
        File version:   1.8s
        MachineType:    32-bit
        Binary Version: 1.8.19.0
        Original Name:  n/a
        Internal Name:  n/a
        Copyright:      Copyright (C) 1994-2007, RAD Game Tools, Inc.
        Comments:       Thank you for using Bink and Smacker!
        Entropy:        6.778
```

Other games that use Bink 1.8s include [Painkiller: Overdose](https://www.pcgamingwiki.com/wiki/Painkiller:_Overdose) and [Ratatouille](https://www.pcgamingwiki.com/wiki/Ratatouille).

I cannot find the Bink 1.8s SDK anywhere but I found some stuff for other versions, 1.8r (2006-10-04) being the closest match. It seems that not much changed for the PC version of the library between 1.8r and 1.8s, we can probably use the 1.8r SDK with the 1.8s DLL to get a good enough approximation. Also [vogonsorg/radgametools](https://github.com/vogonsorg/radgametools) contains a ton of `binkw32.dll`s.

| Version | Source | Files |
| --- | --- | --- |
| 0.8e (1999-04-02) | [miohtama/aliens-vs-predator](https://github.com/miohtama/aliens-vs-predator) | [bink.c](https://github.com/miohtama/aliens-vs-predator/blob/master/source/AvP_vc/3dc/win95/bink.c) [bink.h](https://github.com/miohtama/aliens-vs-predator/blob/master/source/AvP_vc/3dc/win95/bink.h) [binkw32.dll](https://github.com/miohtama/aliens-vs-predator/blob/master/source/AvP_vc/3dc/binkw32.dll) [binkw32.lib](https://github.com/miohtama/aliens-vs-predator/blob/master/source/AvP_vc/3dc/binkw32.lib) [bink_Rad.h](https://github.com/miohtama/aliens-vs-predator/blob/master/source/AvP_vc/3dc/win95/bink_Rad.h) [RAD.H](https://github.com/miohtama/aliens-vs-predator/blob/master/source/AvP_vc/3dc/win95/RAD.H) |
| 0.9h (1999-09-02) | [RetailGameSourceCode/Monopoly](https://github.com/RetailGameSourceCode/Monopoly) | [Bink](https://github.com/RetailGameSourceCode/Monopoly/tree/master/Source/Bink) |
| 1.0p (2000-06-26) | [grayj/Jedi-Academy](https://github.com/grayj/Jedi-Academy) [ioquake/jedi-outcast](https://github.com/ioquake/jedi-outcast) | [bink.h](https://github.com/grayj/Jedi-Academy/blob/master/code/win32/bink.h) [binkw32.lib](https://github.com/grayj/Jedi-Academy/blob/master/code/win32/binkw32.lib) [rad.h](https://github.com/grayj/Jedi-Academy/blob/master/code/win32/rad.h) |
| 1.0q (2000-07-10) | [madebr/OniFoxed](https://github.com/madebr/OniFoxed) [hogsy/OniFoxed](https://github.com/hogsy/OniFoxed) | [BinkHeaders](https://github.com/madebr/OniFoxed/tree/main/BungieFrameWork/BFW_Source/BFW_Bink/BinkHeaders) |
| 1.0t (2000-09-09) | [ProjectNukem/EDuke4_20011026](https://github.com/ProjectNukem/EDuke4_20011026) | [BINK.H](https://github.com/ProjectNukem/EDuke4_20011026/blob/main/Duke4/Engine/Inc/BINK.H) [binkw32.lib](https://github.com/ProjectNukem/EDuke4_20011026/blob/main/Duke4/Engine/Lib/binkw32.lib) [rad.h](https://github.com/ProjectNukem/EDuke4_20011026/blob/main/Duke4/Engine/Inc/rad.h) |
| 1.1d (2001-08-21) | [xerohour/xbox_leak_may_2020](https://github.com/xerohour/xbox_leak_may_2020) | [Bink](https://github.com/xerohour/xbox_leak_may_2020/tree/master/xbox_leak_may_2020/xbox%20trunk/xbox/private/ui/Xdemo/XDemos/XDemos/Bink) |
| 1.5g (2002-05-15) (Xbox) | [historicalsource/kelly-slaters-pro-surfer](https://github.com/historicalsource/kelly-slaters-pro-surfer) | [BINK.H](https://github.com/historicalsource/kelly-slaters-pro-surfer/blob/main/NVL/XBOX/BINK.H) [RAD.H](https://github.com/historicalsource/kelly-slaters-pro-surfer/blob/main/NVL/XBOX/RAD.H) [radbase.h](https://github.com/historicalsource/kelly-slaters-pro-surfer/blob/main/NVL/XBOX/radbase.h) |
| 1.5g (2002-05-15) | [IlyaBisec/HoAE_Evolution_Engine](https://github.com/IlyaBisec/HoAE_Evolution_Engine) | [Bink](https://github.com/IlyaBisec/HoAE_Evolution_Engine/blob/unchanged_neo/COSSACKS2/Bink) |
| 1.5J (2002-06-24) | https://subversion.assembla.com/svn/ub-source113 (username: admin, password: admin) | [bink.h](https://subversion.assembla.com/svn/ub-source113/Utils/bink.h) [binkw32.lib](https://subversion.assembla.com/svn/ub-source113/binkw32.lib) |
| 1.5k (2002-09-09) | [RolphWoggom/shr.tar](https://github.com/RolphWoggom/shr.tar) [Simpsons](https://github.com/FlexodMR/Simpsons) | [win32/Bink](https://github.com/RolphWoggom/shr.tar/tree/master/Simpsons%20Hit%26Run/game/libs/sdks/win32/Bink) |
| 1.5L (2002-09-25) (GC) | [RolphWoggom/shr.tar](https://github.com/RolphWoggom/shr.tar) [Simpsons](https://github.com/FlexodMR/Simpsons) | [GameCube/Bink](https://github.com/RolphWoggom/shr.tar/blob/master/Simpsons%20Hit%26Run/game/libs/sdks/GameCube/Bink) |
| 1.5s (2003-01-14) (Xbox) | [RolphWoggom/shr.tar](https://github.com/RolphWoggom/shr.tar) [Simpsons](https://github.com/FlexodMR/Simpsons) | [XBox/Bink](https://github.com/RolphWoggom/shr.tar/tree/master/Simpsons%20Hit%26Run/game/libs/sdks/XBox/Bink) |
| 1.5v (2003-04-12) | [StrongPC123/Far-Cry-1-Source-Full](https://github.com/StrongPC123/Far-Cry-1-Source-Full) [FarCry](https://github.com/n1f7/FarCry) | [BinkSDK](https://github.com/StrongPC123/Far-Cry-1-Source-Full/tree/main/BinkSDK) |
| 1.5y (2003-09-23) | [seilweiss/incredibles](https://github.com/seilweiss/incredibles) [davidyj/starhome](https://github.com/davidyj/starhome) [betaarchive.com](https://www.betaarchive.com/forum/viewtopic.php?t=23025) [archive.org](https://archive.org/details/radtools-1.5y-2003) | [bink](https://github.com/seilweiss/incredibles/tree/main/include/bink) [BinkSDK](https://github.com/davidyj/starhome/tree/master/trunk/code/server/sdk/External/BinkSDK) [betaarchive.com](https://www.betaarchive.com/forum/viewtopic.php?t=23025) [archive.org](https://archive.org/details/radtools-1.5y-2003) |
| 1.6b (2003-12-09) | [Hyski/PoL1.62.002](https://github.com/Hyski/PoL1.62.002) | [bink](https://github.com/Hyski/PoL1.62.002/tree/master/src/external/bink) |
| 1.6c (2004-01-20) | [KD-lab-Open-Source/qdEngine](https://github.com/KD-lab-Open-Source/qdEngine) | [bink.h](https://github.com/KD-lab-Open-Source/qdEngine/blob/main/src/XLibs/Heap/bink.h) [binkw32.lib](https://github.com/KD-lab-Open-Source/qdEngine/blob/main/src/XLibs/Heap/VC7.1/binkw32.lib) [radbase.h](https://github.com/KD-lab-Open-Source/qdEngine/blob/main/src/XLibs/Heap/radbase.h) |
| 1.8r (2006-10-04) | [osfarrapos/spree](https://github.com/osfarrapos/spree) [callofduty4x/CoD4x_Client_new](https://github.com/callofduty4x/CoD4x_Client_new) | [BinkSDK](https://github.com/osfarrapos/spree/tree/master/project2/Library/BinkSDK) [bink.h](https://github.com/callofduty4x/CoD4x_Client_new/blob/main/src/gfx_d3d/bink.h) [binkw32.dll](https://github.com/callofduty4x/CoD4x_Client_new/blob/main/bin/binkw32.dll) [radbase.h](https://github.com/callofduty4x/CoD4x_Client_new/blob/main/src/gfx_d3d/radbase.h) |
| 1.8w (2007-07-13) | [VSES/SourceEngine2007](https://github.com/VSES/SourceEngine2007) | [bink.h](https://github.com/VSES/SourceEngine2007/blob/master/src_main/common/bink/bink.h) [binkw32.dll](https://github.com/VSES/SourceEngine2007/blob/master/game/bin/binkw32.dll) [binkw32.lib](https://github.com/VSES/SourceEngine2007/blob/master/src_main/lib/common/binkw32.lib) [radbase.h](https://github.com/VSES/SourceEngine2007/blob/master/src_main/common/bink/radbase.h) |
| 1.8x (2007-08-11) | http://bbs.vbstreets.ru/viewtopic.php?t=35098&highlight=bik | [Bink.zip](http://bbs.vbstreets.ru/download/file.php?id=6235&sid=e7e3131e3913bcaacdffa41a1c994efa) |
| 1.9c (2008-01-15) | [yanzipei/CSBTE](https://github.com/yanzipei/CSBTE) [fromasmtodisasm/realistic_ai_mod](https://github.com/fromasmtodisasm/realistic_ai_mod) | [BinkSDK](https://github.com/fromasmtodisasm/realistic_ai_mod/tree/master/Bin32/Sources/CryGame%20C%2B%2B/Solution1/BinkSDK) [bink](https://github.com/yanzipei/CSBTE/tree/master/Library/bink) [binkw32.dll](https://github.com/yanzipei/CSBTE/blob/master/Compiled/cstrike/cl_dlls/binkw32.dll) |
| 1.9i (2008-10-31) (Xbox) | [Hengle/misc_microsoft_gamedev_source_code](https://github.com/Hengle/misc_microsoft_gamedev_source_code) | [Bink/xbox](https://github.com/Hengle/misc_microsoft_gamedev_source_code/tree/master/misc_microsoft_gamedev_source_code/misc_microsoft_gamedev_source_code/extlib/Bink/xbox) |

Files I can't download because I'm not Chinese: https://www.programmerall.com/article/9401563813/ (https://pan.baidu.com/s/1nv5Pm2H Key: 5sx9), https://www.ymcn.org/280985.html (Genuine Bink 1.9c SDK installer)

P.S. I tripped and learned too much while assembling this page. See [IgaCells.tsc](IgaCells.tsc).