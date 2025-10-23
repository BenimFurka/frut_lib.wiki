# Frut Language Documentation

Welcome to the Frut language documentation!

## Getting Started

- [Quick Start Guide](./Quick-Start.md) - Get up and running with Frut
- [Language Reference](./Language-Reference.md) - Complete syntax and language features
- [Type System](./Type-System.md) - Understanding Frut's type system
- [Standard Library](./Standard-Library.md) - Built-in functions and types
#- lol no

## Overview

Frut is a statically-typed language with the following key features:

- Static typing with type inference
- Support for basic data types: `int`, `double`, `bool`, `string`
- Control flow constructs: `if/elif/else`, `while` loops
- Function declarations with explicit return types

## Example

```rust
// Function definition
func add(a: int, b: int): int {
    return a + b;
}

// Variable declarations
var x: int = 10;
var y: int = 20;

// Conditionals
if x > y {
    println("x is greater than y");
} else {
    println("y is greater than or equal to x");
}

// Function call
println("Sum: " + add(x, y) as string);
```