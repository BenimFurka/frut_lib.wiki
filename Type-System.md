# Type System

Frut is a statically-typed language. This document explains the type system in detail.

## Type Annotations

Variables and function parameters can have explicit type annotations. For a
variable the annotation may be omitted when there is an initializer - the type
is then inferred:

```frut
var x: int = 10;
var name: string = "Frut";
var inferred = 10;          // int, inferred from the initializer

func add(a: int, b: int): int {
    return a + b;
}
```

Function parameters and struct fields always need explicit types. The return
type may be omitted, in which case it is `void`.

## Primitive and Built-in Types

| Type | Description |
|---|---|
| `int` | 64-bit signed integer |
| `double` | 64-bit IEEE-754 float |
| `bool` | `true` / `false` |
| `string` | UTF-8 text |
| `bytes` | raw byte buffer |
| `void` | absence of a value |
| `[T; N]` | fixed-length array of `N` elements of type `T` |
| `any` | unconstrained type (see below) |

## Type Conversion

### Explicit Conversion

Use `as` to convert explicitly. These casts are valid:

```frut
var x: int = 42;
var y: double = x as double;  // int  -> double
var i: int = 3.9 as int;      // double -> int (truncates)
var s: string = x as string;  // any   -> string
var b: bool = 1 as bool;      // int   -> bool (0 = false)
var n: int = true as int;     // bool  -> int (true = 1)
var from_str: int = "12" as int;      // string -> int
var from_strf: double = "1.5" as double; // string -> double
```

`double -> int` truncates toward zero (`-3.9 as int == -3`). `string -> int` /
`string -> double` require parseable text - a non-numeric string is a **runtime
error** (`parse` failure), not a compile-time one. Any type can be cast to
`string`. Casting a type to itself is always valid.

### No Implicit Conversion

There are **no implicit numeric conversions**. The two sides of an arithmetic
or comparison operator must have the same type, so mixing `int` and `double`
requires an explicit cast:

```frut
var a: int = 1;
var b: double = 2.0;
// var c = a + b;           // Error: mismatched types int and double
var c: double = (a as double) + b;   // OK
```

The one exception is `+` when the left operand is a `string`: the right side
is converted to text for concatenation (`"n = " + 42` is valid).

`any` is a special type used where a static type cannot be pinned down (for
example the element type of `payload()` whose variants disagree, or an empty
array literal). Operations on `any` are allowed but their result type is
`any` until it is assigned to a concretely typed slot.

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

## Types (records)

Define types with named fields and construct them via literal syntax:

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

## Enums

Enums are tagged unions with optional positional payloads:

```frut
enum Shape {
    Circle(double),
    Rect(double, double),
}

var s: Shape = Shape.Circle(2.0);
```

The payload type of a variant is checked at construction, and enum values are
matched with `match` (which must be exhaustive). Each enum has generated
`is_Variant()` and `payload()` methods. See [Language Reference](./Language-Reference.md#enums).

## Arrays

Arrays use the type `[T; N]`. The length is part of the type, and an array
literal's length must match:

```frut
var a: [int; 3] = [1, 2, 3];
var b: [int; 3] = a;      // OK
// var c: [int; 2] = a;   // Error: lengths differ
```

Indexing and element assignment require an `int` index, and the index is
**bounds-checked at runtime** (out-of-range is a runtime error):

```frut
var first: int = a[0];
a[2] = 42;
```

The literal `[]` gets its element type from the expected type
(`var v: [int; 0] = [];`); with no expected type it is inferred as
`[any; 0]`.

`len()` works on every array. Arrays compare with `==` structurally
(element-by-element, same length); see [Equality](#equality).

## Extensions

Extend types with methods and associated functions using `ext` blocks. Methods
take `self` explicitly:

```frut
import std.io.*;

type Example { x: int; y: int; }

ext Example {
    func display(self: Example) {
        println("Example { x: ${self.x}, y: ${self.y} }");
    }
}

var e: Example = Example { x: 1, y: 2 };
e.display();
```

For full syntax, see [Language Reference](./Language-Reference.md#extensions-methods-on-types).

## Generic Types

Types, enums and interfaces may be parameterized:

```frut
type Box<T> { value: T; }
enum Option<T> { Some(T), None }
interface Container<T> { func get(self, i: int): T; }

var b: Box<int> = Box { value: 1 };
var o: Option<string> = Option.Some("hi");
```

Instantiations with different arguments are distinct types: `Box<int>` is not
assignable to `Box<string>`. Type arguments are inferred from literals,
constructors and annotations, or written explicitly (`Box.new<int>(42)`).

A type parameter may carry an interface bound, e.g. `func f<T: Shape>(...)`.

## Generic Methods

`ext Box<T> { ... }` extends every instantiation. Method signatures and bodies
see `T`, and a call substitutes the receiver's type arguments into the
signature:

```frut
ext Box<T> {
    func new(value: T): Box<T> { return Box { value: value }; }
    func get(self: Box<T>): T { return self.value; }
}

var i: Box<int> = Box.new(1);
var n: int = i.get();      // T := int
```

When a type argument cannot be derived from the receiver, it is inferred from
the argument types (`Box.new(42)` -> `Box<int>`) or from the expected type
(`var b: Box<int> = Box.empty();`). A type variable that is still unbound after
inference is an error at a concrete call site; inside a generic function body
its own parameters stay open (see [Language Reference](./Language-Reference.md#methods-on-generic-types)).

## Interfaces

An interface lists method signatures; a type implements it with an `ext Type : Interface { ... }` block:

```frut
interface Shape {
    func area(self): int;
}

type Rect { w: int; h: int; }

ext Rect : Shape {
    func area(self: Rect): int { return self.w * self.h; }
}

func total(s: Shape): int { return s.area(); }
```

A value of interface type accepts any implementing type, and an array of
interface type can hold a mix of implementors. A generic type may implement a
generic interface (`ext MyVec<T> : Container<T>`); the check substitutes the
interface's type arguments before comparing signatures.

## Equality

`==` / `!=` require both operands to have the same static type and compare
values **structurally**:

| Type | Equality |
|---|---|
| `int`, `bool`, `string`, `bytes` | value equality |
| `double` | compared by bit pattern: `NaN == NaN` is `true`, and `0.0 != -0.0`. (Division by zero is a runtime error, so a `NaN` is hard to produce.) |
| struct `T` | same type name and all fields equal (field order is irrelevant) |
| enum `E` | same type name, same variant, and equal payloads |
| array `[T; N]` | same element type/length and all elements equal |
| interface `I` | compares the underlying concrete values; two values of different concrete types are not equal |

Because `==` needs matching static types, interface-typed values compare their
runtime contents only when both sides are statically the same interface type.

## Built-in Methods

Primitive and built-in types expose methods without an `ext` block:

| Type | Methods |
|---|---|
| `int` | `abs(): int` |
| `double` | `abs(): double` |
| `string` | `len(): int`, `lower(): string`, `upper(): string`, `contains(sub: string): bool` |
| `bool` | `to_int(): int` |
| `bytes` | `len(): int`, `at(i: int): int`, `slice(start: int, end: int): bytes` |
| `[T; N]` | `len(): int` |
| enum | `is_Variant(): bool`, `payload(): [T; N]` |

Notes:

- `string.len()` counts Unicode scalar values (characters), not bytes; use
  `std.strings.len` / `std.bytes` for byte lengths.
- Arrays are bounds-checked at runtime; `arr[i]` outside `0..len` is a runtime
  error.
- `payload()` returns the current variant's payload; see [Enums](./Language-Reference.md#enums)
  for how its static type (`[T; N]`, `N` = total payload positions) relates to
  the runtime length.
