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

// The type annotation is optional - it is inferred from the initializer
var name = "World";        // string
println("Hello, ${name}!");

// Basic arithmetic
var x = 10;                // int
var y = 20;                // int
var z = x + y;             // int
println("Sum: ${z}");
```

## Running the Program

Run your program using the Frut interpreter:

```bash
frut hello.ft
```

Without an explicit entry, the backend runs `<project>/main.ft`.

### Backend CLI options

All Frut backends share one CLI contract:

```
<backend> [OPTIONS] [ENTRY]

  ENTRY                     path to the entry .ft file (default: <project>/main.ft)
  -p, --project <DIR>       project root (default: ENTRY's directory)
  -n, --name <NAME>         this library's import name (default: self)
  -e, --entry <FILE>        explicit entry file (relative to the project dir)
  -l, --lib <NAME>=<PATH>   mount PATH as library NAME (repeatable);
                            std=<PATH> overrides the implicit std
  -f, --format <FORMAT>     output format: text (default) | json
      --no-std              do not mount the standard library
      --version             print the backend version
```

Imports resolve against the module tree `root -> { <name>, std, <libs>... }`,
so `import mylib.math.*` works when `mylib` is mounted with `-l mylib=<path>`.

## A Slightly Bigger Example

```frut
import std.io.*;
import std.math.*;

// Custom record type
type Point {
    x: int;
    y: int;
}

// Methods via an ext block (`Point { x, y }` is field-init shorthand)
ext Point {
    func new(x: int, y: int): Point {
        return Point { x, y };
    }
    func describe(self: Point) {
        println("Point(${self.x}, ${self.y})");
    }
}

// Enum with payloads
enum Shape {
    Circle(double),
    Rect(double, double),
}

var p: Point = Point.new(3, 4);
p.describe();

var s: Shape = Shape.Circle(2.0);

// `match` must be exhaustive
match s {
    Circle(r) => println("circle of radius ${r * r * 3.14159}"),
    Rect(w, h) => println("rect ${w * h}"),
}

// Fixed-length arrays
var fib: [int; 5] = [0, 1, 1, 2, 3];
var i: int = 0;
while i < fib.len() {
    println("fib[${i}] = ${fib[i]}");
    i = i + 1;
}

println("min = ${min(3, 5)}, max = ${max(3, 5)}");
```

## Next Steps

- Learn about [Frut syntax and features](./Language-Reference.md)
- Understand the [type system](./Type-System.md)
- Check out the [standard library](./Standard-Library.md)
