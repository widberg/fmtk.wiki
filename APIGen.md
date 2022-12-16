# Types

## String

# Structs

```plaintext
struct struct_name
    [| "struct_docstring"]
{
    [member0_name:] member0_type
        [| "member0_docstring"],
    ...
};
```

# Endpoints

```plaintext
fn function_name
     [| "function_docstring"]
(
    [arg0_name:] arg0_type
        [| "arg0_docstring"],
    ...
) -> [return_name:] return_type
    [| "return_docstring"];
```