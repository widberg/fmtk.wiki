This page contains various common structures found across many of the file formats. Be on the lookout for these. Consider this a quick reference.

## Pascal Array

```cpp
template<class T>
struct PascalArray
{
    std::uint32_t size;
    T data[size];
};
```

## Pascal Strings

```cpp
struct PascalString
{
    std::uint32_t size;
    char string[size];
};
```

Non-null terminated Pascal string.

```cpp
struct PascalStringNULL
{
    std::uint32_t size;
    char string[size - 1];
};
```

Null terminated Pascal string.

## Associative Array

```cpp
template<class T, class U>
struct AssociativeArray
{
    PascalArray<T> values;
    PascalArray<std::uint8_t> indices;
    PascalArray<U> associatedValues;
};
```

The `indices` array contains information mapping values in `values` to an associated value in `associatedValues` this mapping may be 1-to-1 or many-to-1. The associated value for a value at index `i` in `values` is `associatedValues[indices[i]]`.

## Map

```cpp
template<class T, class U>
struct Map
{
    std::uint32_t size;
    struct Pair
    {
        T key;
        U value;
    } pairs[size];
};
```

`T` is usually a `crc32_t`. Sometimes it is a `std::uint32_t` representing an index or unique ID of some kind.