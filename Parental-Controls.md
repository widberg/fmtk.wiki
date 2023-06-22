On startup, FUEL will check that parental controls are properly set to allow the game to run. If not then a message is shown and the game exits immediately. It does this check by using [`CoCreateInstance`](https://learn.microsoft.com/en-us/windows/win32/api/combaseapi/nf-combaseapi-cocreateinstance) to obtain an [IGameExplorer](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/legacy/ee415254(v=vs.85)), an interface for [Windows Games Explorer](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/legacy/ee417682(v=vs.85)). It then calls [`VerifyAccess`](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/legacy/ee419032(v=vs.85)) using the command-line string that ran the game, not the path to the [GDF](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/legacy/ee417681(v=vs.85)) as expected, more information about `VerifyAccess` can be found in [Adding a Game to Games Explorer](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/legacy/ee417682(v=vs.85)#step-3-call-igameexplorerverifyaccess). If any of the function calls fail or the parental controls are not set up to allow access then the check fails, a message is shown, and the game closes.

![Parental Control - This game is restricted according to parental control.](https://i.imgur.com/A6wYrV5.png)

The text in this window is retrieved from the [embedded error messages](https://github.com/widberg/fmtk/wiki/Embedded-Error-Messages).

A cleaned-up pseudo-code for this procedure follows

```cpp
bool VerifyAccess() {
    IGameExplorer *pIGameExplorer;
    if (CoCreateInstance(CLSID_GameExplorer, NULL, CLSCTX_INPROC_SERVER, IID_PPV_ARGS(&pIGameExplorer)) < 0 || !pIGameExplorer)
        return true;
    bool pfHasAccess = false;
    OLECHAR *bstrGDFBinaryPath = SysAllocString(/* command-line */);
    HRESULT result = pIGameExplorer->VerifyAccess(bstrGDFBinaryPath, &pfHasAccess);
    pIGameExplorer->Release();
    if (result < 0 || pfHasAccess)
        return true;
    MessageBoxW(/* parental controls error message */)
    return false
}
```

| Class Name | UUID | Header File |
| --- | --- | --- |
| `GameExplorer` | `{9A5EA990-3034-4D6F-9128-01F3C61022BC}` | `gameux.h` |
| `IGameExplorer` | `{E7B2FB72-D728-49B3-A5F2-18EBF5F1349E}` | `gameux.h` |
