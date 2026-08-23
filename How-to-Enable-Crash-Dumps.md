To enable crash dumps for FUEL, save the following snippet to a file called `Enable_FUEL_CrashDumps.reg` and double-click it. You may need to run it as administrator, confirm the registry warning, and/or acknowledge that it was successful.

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps\FUEL.exe]
"DumpCount"=dword:00000010
"DumpType"=dword:00000002
```

Afterward, you may use regedit to check that the key was added and the values are correct. The next time FUEL crashes, you will find a file with a name like `FUEL.exe.47948.dmp` in `%LOCALAPPDATA%\CrashDumps`. Also, make sure to note down what you were doing in-game at the time of the crash before you forget, i.e., where you were in the map, if you were in a race, if you were teleporting somewhere, what vehicle you were using, etc...

For more information and options, read [Collecting User-Mode Dumps](https://learn.microsoft.com/en-us/windows/win32/wer/collecting-user-mode-dumps).