# Standard Library

The standard library is provided by the `frut_std` crate and used by the interpreter/runtime.

- Crate: https://crates.io/crates/frut_std
- Source: `frut_std/src/lib.rs`

> Note: The standard library is under active development. Primitive methods are experimental and may not fully work yet.

## Built-ins

Available globally once registered by the runtime:

- `print(string): void`
- `println(string): void`
- `input(string): string`  // prompts and returns a line without trailing newline

These are also re-exported via `std.io`.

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

- `abs_i(int): int`
- `abs_d(double): double`
- `min_i(int, int): int`
- `min_d(double, double): double`
- `max_i(int, int): int`
- `max_d(double, double): double`

## Primitive methods (experimental)

Methods dispatched on primitive values at runtime:

- `string.len(): int`
- `string.contains(string): bool`
- `int.abs(): int`
- `double.abs(): double`
- `bool.to_int(): int`

> Experimental. Some primitive methods may not work in all contexts yet.

## Using with the interpreter

The `frut_interp` crate wires the standard library into the runtime so you can call these functions directly when running programs with the interpreter.