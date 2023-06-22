[`CoCreateInstance`](https://learn.microsoft.com/en-us/windows/win32/api/combaseapi/nf-combaseapi-cocreateinstance)

[`VerifyAccess`](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/legacy/ee419032(v=vs.85))

`GameExplorer` `{9A5EA990-3034-4D6F-9128-01F3C61022BC}` `gameux.h`

`IGameExplorer` `{E7B2FB72-D728-49B3-A5F2-18EBF5F1349E}` `gameux.h`

```cpp
IGameExplorer *pIGameExplorer;
CoCreateInstance(CLSID_GameExplorer, NULL, CLSCTX_INPROC_SERVER, IID_PPV_ARGS(&pIGameExplorer))
```
