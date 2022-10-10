# Out-of-line HookCash

HookCash can be written in a separate file with the `.hc` extension.

# In-line HookCash

HookCash can be written alongside source code in the same file where lines to be evaluated as HookCash begin with `//$`. Only whitespace is allowed before this token.

# Directives

## Module

A module corresponds to a target PE file, `.exe` or `.dll`, loaded into the hooked process's memory space.

## Version

A version corresponds to a known distribution of a target PE file, identified by its hash. This makes it easier to provide known addresses for each binary version.

## Symbol

A symbol is a version-agnostic representation of an address in a binary. After a symbol has been successfully calculated using its Address directives, it can be used.

## Address

An address provides instructions on how to calculate the address for a symbol based on its version. These calculations are done using [Operations](#Operations).

# Operations

Operator precedence is the same as in C, assuming Pattern Match has the same precedence as a function call. Parentheses can be used to change the sequence of evaluation.

## Pattern Match

`[ byte_pattern ... ]`

Searches for the first occurrence of the pattern in the module text segment and evaluates to the address of the first byte of the matched pattern. A `byte_pattern` is described as follows.

`XX` where `XX` is a hexadecimal byte value with no prefix. The search byte must equal this value.  
`??` the search byte may be equal to any value.

## Dereference

`*expression`

The expression to be dereferenced will be treated as a `void**`, the result of the dereference operation will be an address.

## Mathematical Operations

`expression + expression`  
`expression - expression`  
`expression * expression`

Mathematical operations are applied as if the expressions are integers; there is no pointer arithmetic in HookCash.
