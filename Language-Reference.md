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
func greet(name: string): void {
    println("Hello, " + name);
}
```

### Function Calls
```frut
var result: int = add(5, 3);  // result = 8
```
