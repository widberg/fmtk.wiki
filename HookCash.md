# Out-of-line HookCash

# In-line HookCash

# Directives

## Module

## Version

## Symbol

## Address

# Operations

Operator precedence is the same as in C, assuming Pattern Match has the same precedence as a function call. Parentheses can be used to change the sequence of evaluation.

## Pattern Match

`[]`

Searches for the first occurrence of the pattern in the module text segment and evaluates to the address of the first bytes of the matched pattern.

## Dereference

`*`

The dereferenced expression will be treated as a `void**`.

## Mathematical Operations

`+-*`

Mathematical operations are applied as if the expressions are integers; there is no pointer arithmetic in HookCash.
