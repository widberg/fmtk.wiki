### Metadata

Timestamp `2009-05-29 08:40:37`  
PDB Path `d:\work\OffRoad\OffRoadM.pdb`

Version

```plaintext
VS_VERSION_INFO.StringFileInfo.000904b0.Comments:FUEL
VS_VERSION_INFO.StringFileInfo.000904b0.CompanyName:Codemasters
VS_VERSION_INFO.StringFileInfo.000904b0.FileDescription:FUEL
VS_VERSION_INFO.StringFileInfo.000904b0.FileVersion:1, 0, 0, 1
VS_VERSION_INFO.StringFileInfo.000904b0.InternalName:FUEL
VS_VERSION_INFO.StringFileInfo.000904b0.LegalCopyright:Codemasters Copyright (C) 2009
VS_VERSION_INFO.StringFileInfo.000904b0.OriginalFilename:FUEL.exe
VS_VERSION_INFO.StringFileInfo.000904b0.ProductName:FUEL
VS_VERSION_INFO.StringFileInfo.000904b0.ProductVersion:1, 0, 0, 1
VS_VERSION_INFO.VarFileInfo.Translation:04b00009
```

Manifest

```xml
<assembly xmlns="urn:schemas-microsoft-com:asm.v1" manifestVersion="1.0">
  <assemblyIdentity version="1.0.0.0" processorArchitecture="X86" name="Microsoft.Windows.Setup" type="win32"></assemblyIdentity>
  <description>FUEL</description>
  <ms_asmv2:trustInfo xmlns:ms_asmv2="urn:schemas-microsoft-com:asm.v2">
    <ms_asmv2:security>
      <ms_asmv2:requestedPrivileges>
        <ms_asmv2:requestedExecutionLevel level="asInvoker" uiAccess="false"></ms_asmv2:requestedExecutionLevel>
      </ms_asmv2:requestedPrivileges>
    </ms_asmv2:security>
  </ms_asmv2:trustInfo>
</assembly>
```

Sections

```plaintext
        00000000    00001000    00000000    00001000        Header
0    .text    00001000    004e7e45    00001000    004e8000    RE    (Compiler) Code Section
        Entry point    004b476a    00000000    004b476a    00000000        
1    .rdata    004e9000    0010d598    004e9000    0010e000    R    (Compiler) Read-only initialized Data Section  (MS and Borland)
        IAT    004e9000    0000061c    004e9000    0000061c        
        Debug    004e9990    0000001c    004e9990    0000001c        
        Import    005f4b14    000001b8    005f4b14    000001b8        
2    .data    005f7000    00088cdc    005f7000    00037000    RW    (Compiler) Data Section
3    .rsrc    00680000    00064cd8    0062e000    00065000    R    (Compiler) Resource section
        Resources    00680000    00064cd8    0062e000    00064cd8        
4    .reloc    006e5000    000403fe    00693000    00041000    R    (Compiler) Relocations Section
        Relocs    006e5000    0003ee20    00693000    0003ee20        
                006d4000    00001510        Overlay
```

### Matched Patterns

IDA claims that there are a lot of library functions from `Microsoft VisualC 2-14/net runtime`. [Detect-It-Easy](https://github.com/horsicq/Detect-It-Easy) gives the following.

```plaintext
PE32
    Operation system: Windows(95)[I386, 32-bit, GUI]
    Linker: Microsoft Linker(8.00.50727)
    Compiler: EP:Microsoft Visual C/C++(2005)[EXE32]
    Compiler: Microsoft Visual C/C++(14.00.50727)[LTCG/C++]
    Language: C/C++
    Library: Direct3D(9)
    Tool: Visual Studio(2005)
    Sign tool: Windows Authenticode(2.0)[PKCS #7]
    Overlay: Binary
        Certificate: WinAuth(2.0)[PKCS #7]
```

[Signsrch](http://aluigi.altervista.org/mytoolz.htm#signsrch) with my extended [signsrch.sig](https://gist.github.com/widberg/e362bb3897396d83c4440bdfbaddfd01#file-signsrch-sig)

```plaintext
D:\SteamLibrary\steamapps\common\FUEL>signsrch -e FUEL.exe

Signsrch 0.2.4
by Luigi Auriemma
e-mail: aluigi@autistici.org
web:    aluigi.org
  optimized search function by Andrew http://www.team5150.com/~andrew/
  disassembler engine by Oleh Yuschuk

- open file "FUEL.exe"
- 7165200 bytes allocated
- load signatures
- open file C:\Users\widberg\signsrch\signsrch.sig
- 3079 signatures in the database
- start 12 threads
- start signatures scanning:

  offset   num  description [bits.endian.size]
  --------------------------------------------
  008b344a 1299 classical random incrementer 0x343FD 0x269EC3 [32.le.8&]
  00953ac0 3077 tolower [..256]
  00953c40 3076 toupper [..256]
  00954788 2190 CRC32_DS [32.le.68&]
  00955500 841  ima_adpcm step table [16.le.178]
  00955690 648  CRC-32-IEEE 802.3 [crc32.0xedb88320 lenorev 1.1024]
  00955690 641  CRC-32-IEEE 802.3 [crc32.0x04c11db7 le rev int_min.1024]
  009d44a4 1835 Rar29 InitBinEsc [16.le.16]
  009dbfa8 3048 DMC compression [32.le.16&]
  009f5da2 2545 anti-debug: IsDebuggerPresent [..17]
  009f7b39 2417 MBC2 [32.le.248&]
  00a01dc8 650  CRC-32-IEEE 802.3 [crc32.0xedb88320 le rev 1.1024]
  00a01dc8 639  CRC-32-IEEE 802.3 [crc32.0x04c11db7 lenorev int_min.1024]
  00ad41c5 1038 padding used in hashing algorithms (0x80 0 ... 0) [..64]
  00ae4cd8 3032 PADDINGXXPADDING [..16]
  00ad4076 917  SSH RSA id-sha1 OBJ.ID. oiw(14) secsig(3) algorithms(2) 26 [..15]

- 16 signatures found in the file in 2 seconds
- done
```

### Digital Signature

[SignTool](https://learn.microsoft.com/en-us/windows/win32/seccrypto/signtool)

```plaintext
D:\SteamLibrary\steamapps\common\FUEL>SignTool verify /pa /v FUEL.exe

Verifying: FUEL.exe

Signature Index: 0 (Primary Signature)
Hash of file (sha1): 7C9EC729E70AB865BE627922DF12EC11D51E51D2

Signing Certificate Chain:
    Issued to: Class 3 Public Primary Certification Authority
    Issued by: Class 3 Public Primary Certification Authority
    Expires:   Tue Aug 01 18:59:59 2028
    SHA1 hash: 742C3192E607E424EB4549542BE1BBC53E6174E2

        Issued to: VeriSign Class 3 Code Signing 2004 CA
        Issued by: Class 3 Public Primary Certification Authority
        Expires:   Tue Jul 15 18:59:59 2014
        SHA1 hash: 197A4AEBDB25F0170079BB8C73CB2D655E0018A4

            Issued to: Asobo Studio
            Issued by: VeriSign Class 3 Code Signing 2004 CA
            Expires:   Tue Mar 02 18:59:59 2010
            SHA1 hash: BF950C553E391F0264F5840EC42550ED6E54793B

The signature is timestamped: Fri May 29 08:14:56 2009
Timestamp Verified by:
    Issued to: Thawte Timestamping CA
    Issued by: Thawte Timestamping CA
    Expires:   Thu Dec 31 18:59:59 2020
    SHA1 hash: BE36A4562FB2EE05DBB3D32323ADF445084ED656

        Issued to: VeriSign Time Stamping Services CA
        Issued by: Thawte Timestamping CA
        Expires:   Tue Dec 03 18:59:59 2013
        SHA1 hash: F46AC0C6EFBB8C6A14F55F09E2D37DF4C0DE012D

            Issued to: VeriSign Time Stamping Services Signer - G2
            Issued by: VeriSign Time Stamping Services CA
            Expires:   Thu Jun 14 18:59:59 2012
            SHA1 hash: ADA8AAA643FF7DC38DD40FA4C97AD559FF4846DE


Successfully verified: FUEL.exe

Number of files successfully Verified: 1
Number of warnings: 0
Number of errors: 0
```