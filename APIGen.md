`.api`

# Types

## Integral Types

### i8/i16/i32/i64

### u8/u16/u32/u64

## Floating point types

### f32/f64

## String

`string`

Lowers to a pointer to null-terminated char data in languages without first-class string support.

## Variable Length Array

`type[]`

Lowers to a pointer to data and length argument in languages without first-class variable length array support.

## Optional

`?type`

# Enums

```plaintext
enum enum_name
    [{ "enum_docstring" }]
{
    member0_name [= member0_value]
        [{ "member0_docstring" }],
    ...
};
```

# Structs

```plaintext
struct struct_name
    [{ "struct_docstring" }]
{
    [member0_name:] member0_type
        [{ "member0_docstring" }],
    ...
};
```

# Functions

```plaintext
fn function_name
    [{ "function_docstring" }]
(
    [arg0_name:] arg0_type
        [{ "arg0_docstring" }],
    ...
) -> [return_name:] return_type
    [{ "return_docstring" }];
```

In a parameter list, the function name is the argument name. Struct return values are lowered to an output argument pointer to a caller-owned struct which is filled in by the function. Optional return values are lowered to an output argument pointer to a pointer to the underlying type which the function can dereference and set to null. Likewise, optional parameters are a pointer to the underlying type which may be null.

# Namespace

```plaintext
namespace namespace_name
    [{ "namespace_docstring" }]
{
    ...
};
```
