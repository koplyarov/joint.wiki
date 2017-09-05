[[Back to idl|idl]]

# Table of contents
* [Integer](#integer)
* [Floating point](#floating-point)
* [Strings](#strings)
* [Arrays](#arrays)
* [Enumerations](#enumerations)
* [Structures](#structures)
* [Interfaces](#interfaces)

# Integer
* **i8** - 8-bit signed integer
* **i16** - 16-bit signed integer
* **i32** - 32-bit signed integer
* **i64** - 64-bit signed integer
* **u8** - 8-bit unsigned integer
* **u16** - 16-bit unsigned integer
* **u32** - 32-bit unsigned integer
* **u64** - 64-bit unsigned integer
```
i64 fileSize;
```

# Floating point
* **f32** - 32-bit float
* **f64** - 64-bit float
```
f64 velocity;
```

# Strings
```
string filename;
```

# Arrays
```
string[] words;
```

# Enumerations
```
enum State
{
    Start,
    Scanning,
    Idle,
    Error
}
```

# Structures
```
struct Point
{
    f64 X;
    f64 Y;
}
```

# Interfaces
```
interface IStringCache
{
    string Get(string key);
    void Set(string key, string value);
}
```
