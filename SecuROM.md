FUEL uses SecuROM DRM.

FUEL verifies that the game was launched using `SecuLauncher.exe` by checking for a memory-mapped file that `SecuLauncher.exe` creates before launching the `FUEL.exe` process.

Upon launching, the game attempts to [`OpenFileMappingW`](https://learn.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-openfilemappingw) the file `-=[SMS_%s_SMS]=-` where `%s` is replaced with the game executable name `FUEL.exe` to yield the final name `-=[SMS_FUEL.exe_SMS]=-`. It will then [`MapViewOfFile`](https://learn.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-mapviewoffile) and read `0x4C` bytes from this memory mapped file into the beginning of a buffer containing a struct. The members of this struct are later used as arguments to [`SendMessageA`](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-sendmessagea) in several places. This behavior is known as a "spot check." The [Tron: Evolution Mod Documentation on SecuROM](https://tem.nekz.me/reversed/securom.html#spot-check) has more information about spot checks.

In this buffer, the `DWORD` at offset `0x4` represents a `hWnd`, the `DWORD` at offset `0x10` represents a `Msg`, and the `DWORD` at offset `0x4C` represents an `lParam`. Notably the `lParam` member is not copied from the memory-mapped file; instead, it is set to `0x0` before the calls to `SendMessageA`. Following the `lParam` member of the buffer, there are two additional members that are not used as arguments to `SendMessageA` but are set before each call to the function. The `DWORD` immediately following the `lParam` member is always set to `100`. Following that is another `DWORD` which is always set to a pointer to a byte allocated on the stack. Neither of these two members are ever accessed outside of this. No other data in the structure is accessed. The return value of `SendMessageA` is always ignored.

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

[Detect It Easy](https://github.com/horsicq/Detect-It-Easy) claims "Protector: SecuROM(pre-8.03.03)[-]" on `SecuLauncher.exe`. The [PE/SecuROM.2.sg signature file](https://github.com/horsicq/Detect-It-Easy/blob/master/db/PE/SecuROM.2.sg) says that this version is attributed to PE's with a `.securom` section. Some strings that could hint at the version number are "securom_v7_01datasecu", "securom_v7_01rkeysecu", "UserData\securom_v7_01.tmp", "UserData\securom_v7_01.dat", "UserData\securom_v7_01.bak", "E:\vfdev-SecuROM-DRM_7_40\SecuROM_DRM\Wrapper\wrapper.pdb", and "SecuROM User Access Service (V7)". So it's clearly SecuROM 7.xx, where xx is either 01 or 40, I'm leaning 40 because of the pdb path.

[SecuROM 7.xx complete crack manual](https://download.csdn.net/download/yangcheng2503/3998201)

SecuROM has a support FAQ for FUEL: https://support.securom.com/pop_fuel.html

See also: [dfe](dfe)
