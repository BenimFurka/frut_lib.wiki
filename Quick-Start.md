# Quick Start Guide

This guide will help you get started with the Frut language quickly.

## Installation

1. Make sure you have Rust installed on your system
2. Install `frut_interp`:
   ```bash
   cargo install frut_interp
   ```

## Your First Frut Program

Create a new file named `hello.ft`:

```frut
// hello.ft
import std.io.*;

println("Hello, Frut!");

var name: string = "World";
println("Hello, " + name + "!");

// Basic arithmetic
var x: int = 10;
var y: int = 20;
var z: int = x + y;
println("Sum: " + z as string);
```

## Running the Program

Run your program using the Frut interpreter:

```bash
frut examples/hello.ft
```

## Next Steps

- Learn about [Frut syntax and features](./Language-Reference.md)
- Understand the [type system](./Type-System.md)
- Check out the [standard library](./Standard-Library.md)
