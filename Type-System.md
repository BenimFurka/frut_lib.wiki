# Type System

Frut is a statically-typed language. This document explains the type system in detail.

## Type Annotations

Variables and function parameters can have explicit type annotations:

```frut
var x: int = 10;
var name: string = "Frut";

func add(a: int, b: int): int {
    return a + b;
}
```

## Type Conversion

### Explicit Conversion

```frut
var x: int = 42;
var y: double = x as double;  // Convert int to double
var s: string = x as string;  // Convert to string
```

### Implicit Conversion

Some implicit conversions are allowed:
- `int` to `double`
- `int` to `string` (in string context)
- `double` to `string` (in string context)
- `bool` to `string` (in string context)

## Type Checking Rules

### Assignment
```frut
var x: int = 10;    // OK
x = "hello";        // Error: Type mismatch
```

### Function Calls
```frut
func greet(name: string): void {
    println("Hello, " + name);
}

greet(42);  // Error: Expected string, found int
```

### Return Types
```frut
func add(a: int, b: int): int {
    return a + b;  // OK
}

func bad(): int {
    return "oops";  // Error: Expected int, found string
}
```