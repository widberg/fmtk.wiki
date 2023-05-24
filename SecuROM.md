FUEL uses SecuROM DRM.

FUEL verifies that the game was launched using `SecuLauncher.exe` by checking for a memory-mapped file that `SecuLauncher.exe` creates before launching the `FUEL.exe` process.

Upon launching, the game attempts to [`OpenFileMappingW`](https://learn.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-openfilemappingw) the file `-=[SMS_%s_SMS]=-` where `%s` is replaced with the game executable name `FUEL.exe` to yield the final name `-=[SMS_FUEL.exe_SMS]=-`. It will then [`MapViewOfFile`](https://learn.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-mapviewoffile) and read `0x4C` bytes from this memory mapped file into the beginning of a buffer containing a struct. The members of this struct are later used as arguments to [`SendMessageA`](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-sendmessagea) in several places.

In this buffer, the `DWORD` at offset `0x4` represents a `hWnd`, the 
`DWORD` at offset `0x10` represents a `Msg`, and the `DWORD` at offset `0x4C` represents an `lParam`. Notably the `lParam` member is not copied from the memory-mapped file; instead, it is set to `0x0` before the calls to [`SendMessageA`](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-sendmessagea). No other data in the structure is accessed. The return value and lParam parameter of [`SendMessageA`](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-sendmessagea) is always ignored. This behavior is known as a "spot check." The [Tron: Evolution Mod Documentation on SecuROM](https://tem.nekz.me/reversed/securom.html#spot-check) has more information about spot checks.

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

Patching this check out of the game will trigger Games for Windows Live's integrity check and exit the game with an error message. This can be circumvented by also patching the integrity check out of `xlive.dll`, see the [XLive entry](https://github.com/widberg/fmtk/wiki/XLive).

It is surprisingly easy to launch the game without `SecuLauncher.exe` by returning from the function in the game that does this memory-mapped file check with a value of 1. One might expect more stringent copy protection that is less easily defeated.

SecuROM has a support FAQ for FUEL: https://support.securom.com/pop_fuel.html

See also: [dfe](https://github.com/widberg/fmtk/wiki/dfe)