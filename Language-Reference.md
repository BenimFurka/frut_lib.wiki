# Language Reference

This document provides a comprehensive reference for the Frut programming language syntax and features.

## Comments

```frut
// Single-line comment

/*
  Multi-line
  comment
*/
```

## Variables

### Declaration
```frut
var x: int = 12345;
var z: string = "hi";
```

### Imports and Modules

Import standard library modules using dot-separated paths. Use `*` to bring all exported items into scope:

```frut
import std.io.*;
import std.math.*;
```

Terminate import statements with `;`.

## Data Types

### Primitive Types
- `int`: 64-bit signed integer (e.g., `42`, `-7`)
- `double`: 64-bit floating point (e.g., `3.14`, `-0.001`)
- `bool`: Boolean (`true` or `false`)
- `string`: Text (e.g., `"hello"`, `"Frut"`)
- `void`: Represents the absence of a value

### Type Conversion
```frut
var x: int = 42;
var y: double = x as double;
var s: string = x as string;
```

### String Interpolation
```frut
var name: string = "Alice";
var age: int = 30;
println("Name: ${name}, Age: ${age}");
```

### Custom Types

Define record-like types with named fields, construct via literal syntax, and access fields with dot notation:

```frut
import std.io.*;

type Example {
    x: int;
    y: int;
}

var e: Example = Example { x: 1, y: 2 };
println("e.x = " + e.x);
```

## Operators

### Arithmetic
- `+` Addition
- `-` Subtraction
- `*` Multiplication
- `/` Division
- `%` Modulus
- `-` Unary minus

### Comparison
- `==` Equal to
- `!=` Not equal to
- `<` Less than
- `<=` Less than or equal to
- `>` Greater than
- `>=` Greater than or equal to

### Logical
- `&&` Logical AND
- `||` Logical OR
- `!` Logical NOT

## Control Flow

### If-Else
```frut
import std.io.*;

if x > 0 {
    println("Positive");
} elif x < 0 {
    println("Negative");
} else {
    println("Zero");
}
```

### While Loop
```frut
import std.io.*;

var i: int = 0;
while i < 5 {
    println(i);
    i = i + 1;
}
```

## Functions

### Declaration
```frut
func add(a: int, b: int): int {
    return a + b;
}
```

```frut
import std.io.*;

func greet(name: string): void {
    println("Hello, " + name);
}
```

### Function Calls
```frut
var result: int = add(5, 3);  // result = 8
```

## Extensions (Methods on types)

You can extend types with methods and associated functions using `ext` blocks. Methods explicitly take `self` as the first parameter:

```frut
import std.io.*;

type Example { x: int; y: int; }

ext Example {
    func display(self: Example) {
        println("Example { x: " + self.x + ", y: " + self.y + " }");
    }

    func create(x: int, y: int): Example {
        return Example { x, y };
    }
}

var ex: Example = Example.create(1, 2);
ex.display();
```
