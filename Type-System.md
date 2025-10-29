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
import std.io.*;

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

## Types

You can define types with named fields and construct them via literal syntax:

```frut
import std.io.*;

type Example {
    x: int;
    y: int;
}

var e: Example = Example { x: 1, y: 2 };
println(e.x);
```

Field access uses dot notation (`e.x`). See more examples in the [Language Reference](./Language-Reference.md#custom-types).

## Extensions

Extend types with methods and associated functions using `ext` blocks. Methods take `self` explicitly:

```frut
import std.io.*;

ext Example {
    func display(self: Example) {
        println("Example { x: " + self.x + ", y: " + self.y + " }");
    }
}

var e: Example = Example { x: 1, y: 2 };
e.display();
```

For full syntax, see [Language Reference](./Language-Reference.md#extensions-methods-on-types).