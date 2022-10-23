# Sinker

Instrument Windows binaries hook, line, and sinker at runtime with this convenient all-in-one hook specification and instantiation suite. Sinker DSL is a simple domain-specific language for specifying addresses in a loaded module programmatically. The Sinker Compiler makes it easy to amalgamate many Sinker DSL files and produce `.def` headers for easy use of the Sinker Runtime Library from C/C++. The Sinker Runtime Library uses [PolyHook_2_0](https://github.com/stevemk14ebr/PolyHook_2_0) to install the specified hooks into a module at runtime.

## Sinker DSL

Sinker DSL can be written out-of-line in a separate file with the `.skr` extension. It can also be written inline alongside source code in the same file where lines to be evaluated as Sinker DSL begin with `//$`. Only whitespace is allowed before this token on a line. Any file with an extension other than `.skr` is assumed to be a source code file.

### Types

#### Directive

#### Identifier

#### Integer Literal

#### String Literal

#### Boolean Literal

#### Expression

### Directives

#### Module

A module corresponds to a target PE file, `.exe` or `.dll`, loaded into the injected process's memory space.

`module <module_name:identifier> <lpModuleName:string>;`

#### Variant

A variant corresponds to a known distribution of a target PE file, identified by its hash. This makes it easier to provide known addresses for each binary variant.

`variant <module_name:identifier> <variant_name:identifier> <sha256_hash:string>;`

#### Symbol

A symbol is a variant-agnostic representation of an address in a binary. After a symbol has been successfully calculated using its Address directives, it can be used.

`symbol <module_name:identifier> <symbol_name:identifier> <required:boolean> <type:string>;`

#### Address

An address provides instructions on how to calculate the address for a symbol based on its variant. These calculations are done using the set of [Sinker DSL Operations](#Operations).

`address <module_name:identifier> <symbol_name:identifier> <variant_name:identifier> <expression:expression>;`

### Operations

Operator precedence is the same as in C, assuming Pattern Match has the same precedence as a function call. Parentheses can be used to change the sequence of evaluation.

#### Pattern Match

`[ byte_pattern ... ]`

Searches for the first occurrence of the pattern in the module text segment and evaluates to the address of the first byte of the matched pattern. A `byte_pattern` is described as follows.

`XX` where `XX` is a hexadecimal byte value with no prefix. The search byte must equal this value.  
`??` the search byte may be equal to any value.

#### Dereference

`*expression`

The expression to be dereferenced will be treated as a `void**`, the result of the dereference operation will be an address, `void*`. System endianness will be used.

#### Mathematical Operations

`expression + expression`  
`expression - expression`  
`expression * expression`

Mathematical operations are applied as if the expressions are integers; there is no pointer arithmetic in Sinker DSL.

## Sinker Compiler

## Sinker Runtime Library
