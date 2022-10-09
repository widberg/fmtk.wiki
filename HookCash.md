# Out-of-line HookCash

HookCash can be written in a separate file with the `.hc` extension.

# In-line HookCash

HookCash can be written alongside source code in the same file where lines to be evaluated as HookCash begin with `//$`. Only whitespace is allowed before this token.

# Directives

## Module

## Version

## Symbol

## Address

# Operations

Operator precedence is the same as in C, assuming Pattern Match has the same precedence as a function call. Parentheses can be used to change the sequence of evaluation.

## Pattern Match

`[ byte_pattern ... ]`

Searches for the first occurrence of the pattern in the module text segment and evaluates to the address of the first byte of the matched pattern. A `byte_pattern` is described as follows.

`XX` where each `X` is either a hexadecimal digit or a `?`. `X` symbolizes the value and `?` symbolizes a wildcard.  
`XX:YY` where each `X` is a hexadecimal digit and each `Y` is a hexadecimal digit. Here, `X` symbolizes the value and `Y` symbolizes the mask. The mask is applied to the searched byte, then it is compared to the value.

## Dereference

`*expression`

The expression to be dereferenced will be treated as a `void**`, this the result of the dereference operation will be an address.

## Mathematical Operations

`expression + expression`  
`expression - expression`  
`expression * expression`

Mathematical operations are applied as if the expressions are integers; there is no pointer arithmetic in HookCash.
