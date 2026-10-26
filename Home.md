# Frut Language Documentation

Welcome to the Frut language documentation!

## Getting Started

- [Quick Start Guide](./Quick-Start.md) - Get up and running with Frut
- [Language Reference](./Language-Reference.md) - Complete syntax and language features
- [Type System](./Type-System.md) - Understanding Frut's type system
- [Standard Library](./Standard-Library.md) - Built-in modules and their API

## Crates

- frut_lib (core library): https://crates.io/crates/frut_lib
- frut_interp (interpreter CLI): https://crates.io/crates/frut_interp
- frut_std (standard library): https://crates.io/crates/frut_std

## Overview

Frut is a statically-typed language. `frut_lib` provides the whole front end
(lexer, parser, AST, import resolver, semantic analyzer, type system) plus a
runtime value model and native-function registry; a backend such as
`frut_interp` executes the analyzed program.

Key features:

- Primitive types: `int`, `double`, `bool`, `string`, `bytes`, `void`
- Fixed-length arrays: `[T; N]`, with literals `[a, b, c]` and indexing `arr[i]`
- Control flow: `if / elif / else`, `while`, `break`, and exhaustive `match`
- Functions with optional return type (defaults to `void`) and generics
- Custom `type` records, `enum` (with payloads), and `interface`s
- `ext` blocks for methods/associated functions, including interface impls
- Generic types, enums, functions and methods with type inference
- String interpolation (`"${expr}"`)
- Multi-file modules with `import` resolution
- `foreign func` declarations bound to host natives

## Example

```frut
import std.io.*;

// Function definition
func add(a: int, b: int): int {
    return a + b;
}

// Variable declarations (the type is inferred when omitted)
var x = 10;
var y = 20;

// Conditionals
if x > y {
    println("x is greater than y");
} else {
    println("y is greater than or equal to x");
}

// Function call and string interpolation
println("Sum: ${add(x, y)}");
```
