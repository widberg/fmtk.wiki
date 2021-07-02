This page contains various common structures found across many of the file formats.

## Associative Array

```cpp
PascalArray<T> values;
PascalArray<std::uint8_t> indices;
PascalArray<U> associatedValues;
```

The `indices` array contains information mapping values in `values` to an associated value in `associatedValues` this mapping may be 1-to-1 or many-to-1. The associated value for a value at index `i` in `values` is `associatedValues[indices[i]]`.