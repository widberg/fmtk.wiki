The file `FuelUpdate.exe` does not actually come with the game, it is included in updates downloaded by GFWL. If there is an update available, the game is given a path to the directory containing the update files downloaded by GFWL, one of which being `FuelUpdate.exe`.

If `XLiveGetUpdateInformation` `@5022` returns a positive value, the game attempts to update itself. This is done by launching a new process that takes the currently running game process handle as a command-line parameter. This process is launched using [`ShellExecuteW`](https://learn.microsoft.com/en-us/windows/win32/api/shellapi/nf-shellapi-shellexecutew) with the open verb.

The exact function call is `ShellExecuteW(NULL, L"open", File, Parameters, NULL, SW_SHOW);`. At the time of calling, the value of `File` is the path to the update directory concatenated with `L"FuelUpdate.exe"` and the value of `Parameters` is `L"/p %Ix /r "` where the `%Ix` format specifier has been replaced with the hexadecimal representation of a duplicate of the currently running `FUEL.exe` processes handle.

Presumably, the `/p` option is short for "process" given that it accepts a process handle as a value. The `/r` could be for "restart", meaning that `FuelUpdate.exe` would restart the game after updating it.
