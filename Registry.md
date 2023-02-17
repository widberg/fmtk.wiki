## Keys

Certain values in the registry are able to be overridden by the [config.opt file](https://github.com/widberg/fmtk/wiki/config.opt).

### Version

It is unclear how the `Version` key's value is determined. The value does not appear to have changed between FUEL and Up.

### VideoResolution

The `VideoResolution` registry key is encoded as [`(height << 16) | width`](https://steamcommunity.com/sharedfiles/filedetails/?id=1165389489), that is, the height component is the upper 16 bits of the 32-bit `REG_DWORD` value and the width component is the lower 16 bits. So `width=1920=0x0780, height=1080=0x0438` becomes `VideoResolution=0x04380780`.

## Registry Contents

A formatted dump of the result of running `reg query HKEY_CURRENT_USER\SOFTWARE\FUEL /s` follows.

```plaintext
HKEY_CURRENT_USER\SOFTWARE\FUEL
    Version                 REG_DWORD    0x5887c8ac
    VideoMode               REG_DWORD    0x0
    VideoResolution         REG_DWORD    0x4380780
    VideoAdapter            REG_DWORD    0x0
    VideoPref               REG_DWORD    0x2
    VideoMultisample        REG_DWORD    0x8
    VideoAnisotropic        REG_DWORD    0x10
    VideoHDRI               REG_DWORD    0x1
    VideoSFX                REG_DWORD    0x0
    VideoShadowMap          REG_DWORD    0x1
    BitmapEnable            REG_DWORD    0x0
    VideoCubeMap            REG_DWORD    0x1
    VideoTextureQuality     REG_DWORD    0x0
    VideoTextureFiltering   REG_DWORD    0x2
    InvertYAxis             REG_DWORD    0x0
    MouseSensitivity        REG_DWORD    0x32
    PadsSensitivity         REG_DWORD    0x32
    NbPlayer                REG_DWORD    0x1
    UserLanguageID          REG_SZ       1033

HKEY_CURRENT_USER\SOFTWARE\FUEL\Controls00
    NbContext                  REG_DWORD    0x3
    Control.00.00.Primary      REG_DWORD    0x1effff
    Control.00.00.Secondary    REG_DWORD    0xfffd
    Control.00.01.Primary      REG_DWORD    0x20ffff
    Control.00.01.Secondary    REG_DWORD    0xfffd
    Control.00.02.Primary      REG_DWORD    0x11ffff
    Control.00.02.Secondary    REG_DWORD    0xfffd
    Control.00.03.Primary      REG_DWORD    0x1fffff
    Control.00.03.Secondary    REG_DWORD    0xfffd
    Control.00.04.Primary      REG_DWORD    0xcbffff
    Control.00.04.Secondary    REG_DWORD    0xfffd
    Control.00.05.Primary      REG_DWORD    0xcdffff
    Control.00.05.Secondary    REG_DWORD    0xfffd
    Control.00.06.Primary      REG_DWORD    0xc8ffff
    Control.00.06.Secondary    REG_DWORD    0xfffd
    Control.00.07.Primary      REG_DWORD    0xd0ffff
    Control.00.07.Secondary    REG_DWORD    0xfffd
    Control.00.08.Primary      REG_DWORD    0x4fffff
    Control.00.08.Secondary    REG_DWORD    0xfffd
    Control.00.09.Primary      REG_DWORD    0x1ffff
    Control.00.09.Secondary    REG_DWORD    0xfffd
    Control.00.10.Primary      REG_DWORD    0x13ffff
    Control.00.10.Secondary    REG_DWORD    0xfffd
    Control.00.11.Primary      REG_DWORD    0x1cffff
    Control.00.11.Secondary    REG_DWORD    0xfffd
    Control.00.12.Primary      REG_DWORD    0x39ffff
    Control.00.12.Secondary    REG_DWORD    0xfffd
    Control.00.13.Primary      REG_DWORD    0x1dffff
    Control.00.13.Secondary    REG_DWORD    0xfffd
    Control.00.14.Primary      REG_DWORD    0x52ffff
    Control.00.14.Secondary    REG_DWORD    0xfffd
    Control.00.15.Primary      REG_DWORD    0x21ffff
    Control.00.15.Secondary    REG_DWORD    0xfffd
    Control.00.16.Primary      REG_DWORD    0x12ffff
    Control.00.16.Secondary    REG_DWORD    0xfffd
    Control.01.00.Primary      REG_DWORD    0x1fffff
    Control.01.00.Secondary    REG_DWORD    0xfffd
    Control.01.01.Primary      REG_DWORD    0x1effff
    Control.01.01.Secondary    REG_DWORD    0xfffd
    Control.01.02.Primary      REG_DWORD    0x11ffff
    Control.01.02.Secondary    REG_DWORD    0xfffd
    Control.01.03.Primary      REG_DWORD    0x20ffff
    Control.01.03.Secondary    REG_DWORD    0xfffd
    Control.01.04.Primary      REG_DWORD    0x14ffff
    Control.01.04.Secondary    REG_DWORD    0xfffd
    Control.01.05.Primary      REG_DWORD    0x15ffff
    Control.01.05.Secondary    REG_DWORD    0xfffd
    Control.01.06.Primary      REG_DWORD    0x16ffff
    Control.01.06.Secondary    REG_DWORD    0xfffd
    Control.01.07.Primary      REG_DWORD    0x17ffff
    Control.01.07.Secondary    REG_DWORD    0xfffd
    Control.02.00.Primary      REG_DWORD    0xc8ffff
    Control.02.00.Secondary    REG_DWORD    0xfffd
    Control.02.01.Primary      REG_DWORD    0xd0ffff
    Control.02.01.Secondary    REG_DWORD    0xfffd
    Control.02.02.Primary      REG_DWORD    0xcdffff
    Control.02.02.Secondary    REG_DWORD    0xfffd
    Control.02.03.Primary      REG_DWORD    0xcbffff
    Control.02.03.Secondary    REG_DWORD    0xfffd
    Control.02.04.Primary      REG_DWORD    0x1cffff
    Control.02.04.Secondary    REG_DWORD    0xfffd
    Control.02.05.Primary      REG_DWORD    0x12ffff
    Control.02.05.Secondary    REG_DWORD    0xfffd
    Control.02.06.Primary      REG_DWORD    0x1ffff
    Control.02.06.Secondary    REG_DWORD    0xfffd
    Control.02.07.Primary      REG_DWORD    0x14ffff
    Control.02.07.Secondary    REG_DWORD    0xfffd
    Control.02.08.Primary      REG_DWORD    0x15ffff
    Control.02.08.Secondary    REG_DWORD    0xfffd
    Control.02.09.Primary      REG_DWORD    0x16ffff
    Control.02.09.Secondary    REG_DWORD    0xfffd
    Control.02.10.Primary      REG_DWORD    0x17ffff
    Control.02.10.Secondary    REG_DWORD    0xfffd
    Control.02.11.Primary      REG_DWORD    0x2cffff
    Control.02.11.Secondary    REG_DWORD    0xfffd
    Control.02.12.Primary      REG_DWORD    0x2dffff
    Control.02.12.Secondary    REG_DWORD    0xfffd
    Control.02.13.Primary      REG_DWORD    0x23ffff
    Control.02.13.Secondary    REG_DWORD    0xfffd
    Control.02.14.Primary      REG_DWORD    0x2effff
    Control.02.14.Secondary    REG_DWORD    0xfffd
    Control.02.15.Primary      REG_DWORD    0xeffff
    Control.02.15.Secondary    REG_DWORD    0xfffd
    Control.02.16.Primary      REG_DWORD    0x13ffff
    Control.02.16.Secondary    REG_DWORD    0xfffd
```
