[FUEL](https://www.pcgamingwiki.com/wiki/Fuel), [WALL-E](https://www.pcgamingwiki.com/wiki/WALL-E), and [UP](https://www.pcgamingwiki.com/wiki/UP) use SecuROM DRM in at least one release. Earlier games either had no DRM or used [StarForce](https://en.wikipedia.org/wiki/StarForce).

See also: [dfe](dfe)

## Active Security Checks

FUEL verifies that the game was launched using `SecuLauncher.exe` by checking for a memory-mapped file that `SecuLauncher.exe` creates before launching the `FUEL.exe` process.

Upon launching, the game attempts to [`OpenFileMappingW`](https://learn.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-openfilemappingw) the file `-=[SMS_%s_SMS]=-` where `%s` is replaced with the game executable name `FUEL.exe` to yield the final name `-=[SMS_FUEL.exe_SMS]=-`. It will then [`MapViewOfFile`](https://learn.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-mapviewoffile) and read `0x4C` bytes from this memory-mapped file into the beginning of a buffer containing a struct. The members of this struct are later used as arguments to [`SendMessageA`](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-sendmessagea) in several places. This behavior is known as a "spot check." The [Tron: Evolution Mod Documentation on SecuROM](https://tem.nekz.me/reversed/securom.html#spot-check) has more information about spot checks.

In this buffer, the `DWORD` at offset `0x4` represents an `hWnd`, the `DWORD` at offset `0x10` represents a `Msg`, and the `DWORD` at offset `0x4C` represents an `lParam`. Notably, the `lParam` member is not copied from the memory-mapped file; instead, it is set to `0x0` before the calls to `SendMessageA`. Following the `lParam` member of the buffer, there are two additional members that are not used as arguments to `SendMessageA` but are set before each call to the function. The `DWORD` immediately following the `lParam` member is always set to `100`. Following that is another `DWORD` which is always set to a pointer to a byte allocated on the stack. Neither of these two members is ever accessed outside of this. No other data in the structure is accessed. The return value of `SendMessageA` is always ignored.

| SendMessageA Call Location |
| --- |
| WinPopup_Z Setup |
| Registry/config.opt Access |
| WinSound_Z Setup |
| D3D_Renderer_Z Setup |
| WinInput_Z Setup |
| Registry Setup |
| SDX Setup - No References |
| WinMovie_Z Setup |

Patching this check out of the game will trigger Games for Windows Live's integrity check and exit the game with an error message. This can be circumvented by also patching the integrity check out of `xlive.dll`, see the [XLive entry](XLive).

It is surprisingly easy to launch the game without `SecuLauncher.exe` by returning from the function in the game that does this memory-mapped file check with a value of 1. One might expect more stringent copy protection that is less easily defeated. It's odd how the game is seemingly doing everything except actually running the spot checks.

## Anti-Disassembly

An anti-disassembly byte pattern appears after the prologue and before the epilogue of some functions called early in the game from `WinMain`. This pattern is `{ 0x4D, 0x61, 0x30, 0x57, 0x79, 0x47, 0x31, 0x6B, 0x6D, x, y, 0x00, 0x00, 0x00 }` which disassembles to

```asm
dec     ebp
popa
xor     [edi+79h], dl
inc     edi
xor     [ebx+6Dh], ebp
db    x
db    y
db    0
db    0
db    0
```

Where `x` is `0x21` for the prologue junk and `0x22` for the epilogue junk, and `y` is unique per function, `0` through `9` inclusive are used in the game, although `8` is missing the epilogue junk, and `6` is missing completely. This variance makes it slightly harder to search for the pattern in the disassembly.

This junk code is meant to throw off linear disassembler state tracking by messing with the base pointer, changing register states, doing weird memory access, and including invalid instructions. Before the pattern, there is always a jump instruction that lands directly after the pattern, so the junk never runs. This trick incurs a minor performance cost due to the extra jump instruction and filling up instruction cache space with junk, which is why it is used sparingly in functions that only run once at startup.

I assume SecuROM provides a macro to use in "important" functions to provide an extra layer of protection against linear disassembly. I am not certain that this comes from SecuROM, but it is DRM-related, so I'll include it here. A point in favor of this being from SecuROM is that earlier games like Ratatouille and WALL-E do not include this pattern.

I have created an equivalent macro

```c
#define INSERT_JUNK(x, y)                     \
    __asm {_emit 0xEB} /*jmp $+0x10*/         \
    __asm {_emit 0x0E}                        \
    __asm {_emit 0x4D} /*dec ebp*/            \
    __asm {_emit 0x61} /*popa*/               \
    __asm {_emit 0x30} /*xor [edi+79h], dl*/  \
    __asm {_emit 0x57}                        \
    __asm {_emit 0x79}                        \
    __asm {_emit 0x47} /*inc edi*/            \
    __asm {_emit 0x31} /*xor [ebx+6Dh], ebp*/ \
    __asm {_emit 0x6B}                        \
    __asm {_emit 0x6D}                        \
    __asm {_emit x}    /*db x*/               \
    __asm {_emit y}    /*db y*/               \
    __asm {_emit 0x00} /*db 0*/               \
    __asm {_emit 0x00} /*db 0*/               \
    __asm {_emit 0x00} /*db 0*/
#define INSERT_JUNK_PROLOGUE(y) INSERT_JUNK(0x21, y)
#define INSERT_JUNK_EPILOGUE(y) INSERT_JUNK(0x22, y)
```

and put together a [playground on godbolt.org](https://godbolt.org/z/rbzK1jnxv) to experiment. And an [IDA Python script](https://gist.github.com/widberg/23d692b65845f49d54ae254db78e48ff#file-ida_find_anti_disassembly-py) to locate, comment, and log all occurrences of this pattern. You can read more about anti-disassembly in [the Anti-Disassembly chapter of Practical Malware Analysis](https://www.kea.nu/files/textbooks/humblesec/practicalmalwareanalysis.pdf#page=360).

## `SecuLauncher.exe.ini`

The GFWL download of FUEL has a file `SecuLauncher.exe.ini` with the content

```ini
[EN-US]
LANGUAGE=0x9
LANGUAGE_SUBIDS=0x1
TITLEID=434D082F
TITLE_NAME=Fuel
[DEFAULT]
LANGUAGE=0xC
LANGUAGE_SUBIDS=0x1
TITLEID=434D082F
TITLE_NAME=Fuel
[DE-DE]
LANGUAGE=0x7
LANGUAGE_SUBIDS=0x1
TITLEID=434D082F
TITLE_NAME=Fuel
[IT-IT]
LANGUAGE=0x10
LANGUAGE_SUBIDS=0x1
TITLEID=434D082F
TITLE_NAME=Fuel
[ES-ES]
LANGUAGE=0xA
LANGUAGE_SUBIDS=0x1
TITLEID=434D082F
TITLE_NAME=Fuel
```

## SecuROM Version

[Detect It Easy](https://github.com/horsicq/Detect-It-Easy) claims "Protector: SecuROM(pre-8.03.03)[-]" on `SecuLauncher.exe`. The [PE/SecuROM.2.sg signature file](https://github.com/horsicq/Detect-It-Easy/blob/master/db/PE/SecuROM.2.sg) says that this version is attributed to PE's with a `.securom` section. Some strings that could hint at the version number are "securom_v7_01datasecu", "securom_v7_01rkeysecu", "UserData\securom_v7_01.tmp", "UserData\securom_v7_01.dat", "UserData\securom_v7_01.bak", "E:\vfdev-SecuROM-DRM_7_40\SecuROM_DRM\Wrapper\wrapper.pdb", and "SecuROM User Access Service (V7)".

[PROTECTiON iD](https://web.archive.org/web/20180909104700/https://pid.wiretarget.com/?f=ProtectionId.690.December.2017.rar) and [MPF](https://github.com/SabreTools/MPF) claim version 07.40.0005 for the EU file and 07.40.0006 for the Russian for the `SecuLauncher.exe` on disc. 
For the updated `SecuLauncher.exe` from the [support FAQ](https://support.securom.com/pop_fuel.html) PROTECTiON iD claims version 07.41.0004 for the EU file and 07.40.0006 for the Russian file. This means the updated Russian file did not have its version bumped.

### EU Disc

![image](https://github.com/user-attachments/assets/225d3631-bafb-4df9-80f2-556c88598b30)

![image](https://github.com/user-attachments/assets/cb6e0022-0fec-4c7f-aa12-11a2f7b931c7)

### RU Disc

![image](https://github.com/user-attachments/assets/8cbe1475-c96f-489a-ab44-a15ccd87d647)

![image](https://github.com/user-attachments/assets/f4b3a97f-b54a-4f26-8e48-df4921cec4c3)

### EU Updated

![image](https://github.com/user-attachments/assets/2746bbf7-4081-4acb-bf80-4ebc87122173)

### RU Updated

![image](https://github.com/user-attachments/assets/8cbe1475-c96f-489a-ab44-a15ccd87d647)

## `SecuLauncher.exe` Logging

There are hundreds of strings of the form `7001EA88D17D54DA72B16211411726458103EA8D4AF0AA8E4544BA39CFA2066E416C0362B871C758297A4B1E2E0658E133AF5DBEBF99C3C61EB7` or with format specifiers `7001B7A764CF4CC1BA4BB0D12C6EBEAA7C76{%s}F597CCC4EDFA143AE05036E86A9019110D159415E44C8D4F9FB49E7DC6823AA3`, with varying hex values throughout; these are encoded/encrypted log messages. The schema for the messages can be derived from the executable alone, but getting any useful text en masse from them is likely impossible without SecuROM's internal tools. You would have to reverse engineer each message type's meaning from every log site. The presence of these strings corroborates [this Hacker News comment](https://news.ycombinator.com/item?id=39166634). Also of note, the [SecuROM™ Diagnostics Tool & Analysis file instructions](https://support.securom.com/analysis.php) links to an [Analysis file components page](https://support.securom.com/analysis_file.php) which states:

> On the other hand, it contains logging information about SecuROM™'s authentication process. Such information is required to determine the reason for a possible SecuROM™ authentication failure. Disclosing that information would provide hints how to circumvent SecuROM™. Please understand that we CANNOT provide it in clear text for security reasons.

The log messages are interesting but not very useful, so I won't spend any more time on them.

## Other Resources

[SecuROM 7.xx complete crack manual](https://download.csdn.net/download/yangcheng2503/3998201)

[Breaking SecuROM 7 - A Dissection](https://lostfilearchives.github.io/08/28/Dissection/) and [its Hacker News thead](https://news.ycombinator.com/item?id=39166399)

SecuROM has a support FAQ for FUEL: https://support.securom.com/pop_fuel.html

[Tron: Evolution Mod Documentation on SecuROM](https://tem.nekz.me/reversed/securom.html)

[Tron: Evolution Mod SecuROM Manual Activation Unlocker](https://github.com/NeKzor/tem/blob/master/unlocker/main.cpp)
