# Standard Library

The standard library is provided by the `frut_std` crate and used by the interpreter/runtime.

- Crate: https://crates.io/crates/frut_std
- Source: `frut_std/src/lib.rs`

> Note: The standard library is under active development.

## Modules

Import modules using dot-separated paths and a wildcard to bring all symbols into scope:

```frut
import std.io.*;
import std.math.*;
```

### `std.io`

- `print(string): void`
- `println(string): void`
- `input(string): string`

### `std.math`

- `min_i(int, int): int`
- `min_d(double, double): double`
- `max_i(int, int): int`
- `max_d(double, double): double`
- `clamp_i(int, int, int): int`
- `clamp_d(double, double, double): double`
- `pi(): double`
- `factorial(int): int`
- `sqrt(double): double`
- `sin(double): double`
- `cos(double): double`
- `tan(double): double`
- `asin(double): double`
- `acos(double): double`
- `atan(double): double`
- `atan2(double, double): double`

## Using with the interpreter

The `frut_interp` crate wires the standard library into the runtime so you can call these functions directly when running programs with the interpreter.