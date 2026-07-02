# Stupid Half-Precision Floating-Point Conversion Table

The game has a half-precision to single-precision floating-point number conversion table where the index is the half-precision floating-point number `reinterpret_cast`'ed to an unsigned short and the value is the single-precision floating-point number. For example, using Clang's built-in __fp16 type:

```c
__fp16 float16_value = 0.5;
float float32_value = float16_to_float32_table[*(unsigned short*)&float16_value];
```

A simple playground for half-precision floating-point numbers is available on Compiler Explorer https://godbolt.org/z/vjcTT3TM9. Compiler Explorer will truncate the output, so I recommend compiling and running it locally with Clang.

This table does not have any Xrefs and was included as part of a math library, but was never used. While programmatically doing this conversion is not [cheap](https://github.com/llvm/llvm-project/blob/b53169dfec89d89b292c550d6f6dec3ed6a61ba5/compiler-rt/lib/builtins/fp_extend_impl.inc#L44), it is probably not worth the size of this table to avoid even if it was used. Since there are `2^16=65536` possible indices and each element, a float, is `4` bytes, the total size of the table is `(2^16)*4B=262144B`. That's 256KiB! The game's executable is 6997.27KiB, which means the percent of the executable that is this table is `256KiB/6997.27KiB=0.036585697=3.66%`. Nearly 4% of the executable is this unused conversion table!

There is also a much smaller table and routine to go from single-precision to half-precision. The code is on Compiler Explorer https://godbolt.org/z/5Tcd5dnn3. Thankfully, they didn't do a table-only approach since that would have been a big table. Since there would be `2^32=65536` possible indices and each element, a half-precision floating-point number, is `2` bytes, the total size of the table is `(2^32)*2B=8589934592B`. That's 8GiB, twice the size of the game disc!

The rest of this page is research pertaining to the provenance and usage of the library that the table originates from. The gist is that it came from some version of [Industrial Light & Magic's OpenEXR](https://en.wikipedia.org/wiki/OpenEXR) between 1.2.2 and 1.4.0a. The smaller table and associated code are used to pack floats into [vertex buffers whose decls contain `FLOAT16`s](https://github.com/widberg/fmtk/wiki/Shader-Information).

## Where did it come from?

The half-precision code is [Industrial Light & Magic's OpenEXR](https://en.wikipedia.org/wiki/OpenEXR) `half` class (`half.h` plus the generated tables `toFloat.cpp` and `eLut.cpp`, originally by Florian Kainz). It participates in link-time code generation, is unmodified, and only the standalone Half library is present. None of the rest of IlmBase/OpenEXR (`Iex`, `Imath`, `IlmThread`, `IlmImf`) is present. Half is the only IlmBase component with no dependency on the others, so it was almost certainly vendored on its own purely for compact float16 storage. That nothing else from OpenEXR is present was checked two ways: the executable's 806 RTTI type descriptors are all Asobo engine types (the `_Z`-suffixed Zouna classes), with none from `Iex`, `Imf`, or `Imath` (and Iex's exception classes are polymorphic, so with RTTI enabled they would show if linked); and a string search finds no OpenEXR image-format markers at all (no attribute names like `dataWindow` or `pixelAspectRatio`, no `20000630` EXR magic).

The two tables in the notes above map directly onto OpenEXR's static members: the big 256 KiB table is `half::_toFloat[1 << 16]` and the smaller table (called `fast_float32_to_float16_table` in https://godbolt.org/z/5Tcd5dnn3) is `half::_eLut[1 << 9]`. In the executable, they are laid out contiguously (`_toFloat` immediately followed by `_eLut`), exactly as `half.cpp` defines them, and both are byte-identical to the tables regenerated from OpenEXR's own generator algorithms.

The tables by themselves are weak evidence of provenance. `_toFloat` is just correct half-to-float for every 16-bit pattern, which any correct implementation reproduces byte-for-byte, and `_eLut` is a fairly natural exponent encoding. What identifies the code specifically as ILM's `half`, rather than a generic or in-house table, is the incidental code that came linked with it: `half::overflow` (the idiosyncratic `volatile float f = 1e10; for (i<10) f *= f` trick for forcing a hardware overflow), the two `printBits` debug helpers with their exact `char[19]` and `char[35]` buffer signatures, and the branch structure and constants of `half::convert`. None of those would be arrived at independently, and all three match FUEL.

### Version range: OpenEXR 1.2.2 to 1.4.0a (2005-08-17 to 2006-08-09)

The binary pins the Half library to one of six releases (`1.2.2`, `1.3.0`, `1.3.1`, `1.3.2`, `1.4.0`, `1.4.0a`), which are all indistinguishable because the Half sources are byte-identical across them. The only commits touching Half in that span are an `#include` quote-style change and a `PLATFORM_WINDOWS` macro rename, neither of which affects codegen. The range is bracketed as follows (commit hashes are from [AcademySoftwareFoundation/openexr](https://github.com/academysoftwarefoundation/openexr), which imports history back to the 1.0.4 CVS snapshot):

* `<= 1.4.0a`. The `half(float)` fast path rounds half-up (`m + 0x1000`) and the zero case stores `_h = 0` without preserving the sign bit. Round-to-nearest-even was introduced 2007-05-03 (`e0e4cb7b`) and zero-sign preservation 2006-11-07 (`e0cfd288`), both after 1.4.0a. FUEL has neither.
* `>= 1.1.1`. `half::convert()` contains the signaling-NaN fix (`return s | 0x7c00 | m | (m == 0)`, visible as `sar/mov 0/sete cl/or`), added 2004-03-12 (`04ba14d5`), first released in 1.1.1.
* `>= 1.2.2`. The static self-test (`const bool half::_itWorks = selftest();` and its string `"Internal error: float/half conversion does not work"`) is absent. It was removed entirely in 1.2.2 (`504e15af`). Because the Half code's dynamic initializer is a `.CRT$XCU` root that `/OPT:REF` cannot drop, and the Half code is linked, a pre-1.2.2 version would necessarily have retained that initializer, `selftest`, and its string. The self-test is reachable only from that initializer, so the code and its string stand or fall together, and their total absence proves the source lacked the self-test.

### An exact release cannot be pinned

The six candidate releases (`1.2.2`, `1.3.0`, `1.3.1`, `1.3.2`, `1.4.0`, `1.4.0a`) are indistinguishable in the executable. The Half sources are byte-identical across them, so they compile to identical machine code for a static build. Nothing in the binary can separate them, and because only the Half library is present, there is no other OpenEXR component whose version-specific code could break the tie. `1.2.2` to `1.4.0a` is the tightest determination the executable supports, and narrowing it to a single release would require external evidence rather than the binary itself.

### Compilation Information

The Half code was compiled from ILM's `half.cpp` source as part of FUEL's own whole-program build (`/GL` plus `/LTCG`), not linked as a prebuilt native object. The evidence is the calling conventions: the Half functions pass arguments in registers that no standard x86 convention uses for parameters.

* The `half(float)` converter (`0x006ce3d0`) takes its output/`this` pointer in `ESI` and returns it in `EAX`, with the float on the stack. Every one of its seven call sites sets the pointer with `lea esi, [...]` right before the `call`.
* `half::convert(int)` (`0x007cd940`) takes its argument in `EAX`.
* `printBits(char[35], float)` (`0x007cda40`) takes its `char*` in `EDI`.

`ESI`, `EDI`, and `EAX` are callee-saved or return registers in `cdecl`, `stdcall`, `thiscall`, and `fastcall`; none of those pass parameters there, and the conventions are not even uniform across the group. Bespoke per-function conventions like these are what `/GL` whole-program codegen produces once the linker can see every call site. A separately compiled native `.obj`/`.lib` has to expose a fixed ABI (`thiscall`/`cdecl`/`stdcall`) that LTCG cannot rewrite, so it would show uniform standard conventions instead.

The surviving unreferenced `_toFloat` table is not evidence either way, and in particular does not imply a prebuilt object. MSVC 8.0 (Visual Studio 2005) has no dead-global-data elimination; that is, the `/Gw` feature, which was not added until Visual Studio 2013. Without it, the compiler emits a translation unit's read-only data as a single `.rdata` contribution, and `/OPT:REF` can only keep or drop that contribution whole, never carve one unreferenced array out of it. `_toFloat` shares that contribution with the referenced `_eLut` and the `1e10` constant used by `half::overflow`, so the whole block is retained and the dead table rides along. `/GL`/LTCG optimizes code (which is what produced the custom conventions) but in this era does not strip individual globals, so the two observations do not conflict.

I was able to verify that compiling the library sources with MSVC8.0 produced functionally identical code to that found in FUEL. The build is not, and cannot be, byte-identical to FUEL (different program, flags, CRT, and whole-program layout under LTCG), but the tables match exactly, the code matches in structure, constants, and `/GL` calling-convention behavior, and the dead-table survival reproduces, which is the most a non-identical toolchain can establish.

## Half symbols in `FUEL.exe`

Image base `0x00400000`. `.text` and `.rdata` are both mapped 1:1 (file offset = VA - image base). Addresses are from the Steam build of `FUEL.exe` (7,165,200 bytes).

| Symbol | VA | File offset | Section | Notes |
| --- | --- | --- | --- | --- |
| `half::_toFloat[1 << 16]` | `0x00955ab0` | `0x00555ab0` | `.rdata` | 262,144 bytes (256 KiB). Zero xrefs, statically linked but never used. |
| `half::_eLut[1 << 9]` | `0x00995ab0` | `0x00595ab0` | `.rdata` | 1,024 bytes. Immediately follows `_toFloat`. Referenced exactly once, from `0x006ce3fe`. |
| `half::half(float)` | `0x006ce3d0` | `0x002ce3d0` | `.text` | Out-of-line float->half converter. Loads `_eLut` at `0x006ce3fe`, slow-path `call half::convert` at `0x006ce41d`. |
| `half::convert(int)` | `0x007cd940` | `0x003cd940` | `.text` | Slow path (denormal/overflow/inf/NaN). Contains the signaling-NaN fix. Overflow branch `call half::overflow` at `0x007cd9d1`. Called only from `0x006ce41d`. |
| `half::overflow()` | `0x007cd910` | `0x003cd910` | `.text` | `volatile float f = 1e10; for (i<10) f *= f;` (its `1e10f` constant is at `0x009dbfa0`). |
| `printBits(char[19], half)` | `0x007cd9f0` | `0x003cd9f0` | `.text` | Free function from `half.cpp`. |
| `printBits(char[35], float)` | `0x007cda40` | `0x003cda40` | `.text` | Free function from `half.cpp`. |

Call sites of `half::half(float)` (`0x006ce3d0`): `0x006cb4ce`, `0x006cb4e6` (FUEL engine usage), plus adjacent conversion wrappers at `0x006ce36c`, `0x006ce383`, `0x006ce3ad`, `0x006ce5b6`, `0x006ce5ce`. There is no static initializer or self-test among them.

Calling conventions are non-standard (whole-program `/GL` codegen): the `0x006ce3d0` converter takes its output pointer in `ESI` and returns it in `EAX`, `half::convert` takes its argument in `EAX`, and `printBits(char[35], float)` takes its `char*` in `EDI`. The float and `half` value arguments are passed on the stack.

## What are the half floats for?

FUEL only ever converts float to half, never half back to float on the CPU (that is why `half::_toFloat` has zero xrefs). The reason is that the halfs are packed into GPU vertex buffers, and the Direct3D 9 vertex fetch hardware expands `FLOAT16` attributes to float on its own. The renderer is D3D9 (`d3d9.dll`, `Direct3DCreate9` are imported), and the specific use is compressing vertex texture coordinates: position stays `FLOAT3`, but UVs are stored as `D3DDECLTYPE_FLOAT16_2` (a `half2`).

### The packing loop

The one real call site of the converter is a vertex-build loop at `0x006cb480` .. `0x006cb514` (calling the converter at `0x006cb4ce` and `0x006cb4e6`). It walks an array of source (authoring) vertices through a `u16` index/remap table (with `0xFFFF` as a "skip" sentinel) and, per vertex, copies the position through at full precision and converts a float UV pair to a `half2`:

Source (authoring) vertex, stride `0x9c` (156 bytes):

| Offset | Type | Field |
| --- | --- | --- |
| `0x00` | `float3` | position (copied verbatim) |
| `0x40` | `float` | u (converted to half) |
| `0x44` | `float` | v (converted to half) |

Destination (compressed) vertex written by this loop:

| Offset | Type | Field |
| --- | --- | --- |
| `0x00` | `float3` | position |
| `0x0c` | `half2` | texcoord0 (from source `0x40` / `0x44`) |

### The D3D9 vertex formats

The Zouna engine defines a family of vertex formats, each a `<Name>Vertex_Z` class with a `GetDecl()` that returns a `D3DVERTEXELEMENT9[]`: `GlobalMeshVertex_Z`, `GroundVertex_Z`, `GroundElementVertex_Z`, `GroundWaterVertex_Z`, `RotshapeVertex_Z`, `SkyVertex_Z`, `SandStormVertex_Z`, `TornadoVertex_Z`, `TornadoSmokeVertex_Z`, `SpecialEffectsVertex_Z`, `SpecialEffectsVertexStatic_Z`, `SpecialEffectsTrailVertex_Z`, `GraphVertex_Z`. Several of these store texcoords as `FLOAT16_2`. For example, `SkyVertex_Z`, whose declaration is at `VA 0x00a2d470`, is a 24-byte vertex with three half2 texcoords:

| Offset | `D3DDECLTYPE` | Usage |
| --- | --- | --- |
| `0x00` | `FLOAT3` | `POSITION0` |
| `0x0c` | `FLOAT16_2` | `TEXCOORD0` |
| `0x10` | `FLOAT16_2` | `TEXCOORD1` |
| `0x14` | `FLOAT16_2` | `TEXCOORD2` |
| | `D3DDECL_END` | |

The packing loop above emits the position plus one half2 texcoord; formats like `SkyVertex_Z` carry up to three. The exact `Vertex_Z` class that the `0x006cb480` loop builds was not pinned down (it lives in a large, tightly packed `/GL` routine), but the output shape (`float3` position plus `half2` texcoords) and the `FLOAT16_2` declarations establish the use.

### Addresses

| What | Address |
| --- | --- |
| `half(float)` converter | `0x006ce3d0` |
| vertex-packing loop | `0x006cb480` .. `0x006cb514` (converter calls at `0x006cb4ce`, `0x006cb4e6`) |
| `SkyVertex_Z` `D3DVERTEXELEMENT9[]` | `VA 0x00a2d470` (file `0x0062d470`) |
| `"SkyVertex_Z::GetDecl()"` string | `VA 0x009d9494` |
| decl accessor thunk (`mov eax, 0xa2d470; ret`) | `0x0086dfd0` |
| decl registration / `CreateVertexDeclaration` wrapper | around `0x00865100`, calling `0x00852300` |
| D3D9 imports | `d3d9.dll`, `Direct3DCreate9` (`0x009f54a6`) |
