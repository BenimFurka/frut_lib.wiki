# Language Reference

Syntax and semantics of the Frut programming language.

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

### Type Inference

The type annotation is optional when an initializer is present - the type is
inferred from the initializer expression:

```frut
var x = 10;        // int
var pi = 3.14;     // double
var s = "hi";      // string
var ok = true;     // bool
var p = Point { x: 1, y: 2 };  // Point
var c = Color.Red;              // Color
var a = [1, 2, 3];              // [int; 3]
var v = compute(1, 2);          // return type of compute
```

The initializer is mandatory for inference; `var x;` without a type and an
initializer is not allowed. A `void` initializer (e.g. a call to a function
returning `void`) is rejected. Function parameters and struct fields always
require explicit types.

### Assignment

```frut
var x = 1;
x = 2;              // variable
p.x = 10;           // struct field
arr[0] = 42;        // array element
```

## Imports and Modules

Import standard-library or mounted modules with dot-separated paths. Use `*` for
all exported items or name one item:

```frut
import std.io.*;        // all symbols of std.io
import std.math.*;      // all symbols of std.math
import std.io.println;  // a single symbol
```

Import statements end with `;`. The module tree is rooted at
`root -> { <name>, std, <libs>... }`; mounted libraries are addressed by name
(see [Quick Start](./Quick-Start.md)).

Braced imports such as `import foo.{a, b};` are not supported. Use one
statement per symbol. In `import foo.bar.baz;`, the trailing component is the
imported item.

Imported symbols are ordinary definitions. Duplicate imports, overlapping
wildcards, and collisions with local top-level definitions are compile errors;
there is no "last wins" behavior.

## Data Types

### Primitive Types
- `int`: 64-bit signed integer (e.g., `42`, `-7`)
- `double`: 64-bit floating point (e.g., `3.14`, `-0.001`)
- `bool`: Boolean (`true` or `false`)
- `string`: UTF-8 text (e.g., `"hello"`, `"Frut"`)
- `bytes`: raw byte buffer
- `void`: Represents the absence of a value

### Type Conversion

`expr as T` performs an explicit cast. Valid casts:

- `int -> double`, `double -> int` (`double -> int` truncates toward zero,
  e.g. `3.9 as int == 3`, `-3.9 as int == -3`);
- `bool -> int` (`true == 1`), `int -> bool` (nonzero is `true`);
- `string -> int` / `string -> double` (the text must parse; a non-numeric
  string is a runtime error);
- any type `-> string` (a textual rendering; `double` uses its default form);
- `T -> T` (identity).

`bytes -> string` is allowed but yields a debug-style rendering such as
`"bytes[68 69]"`, not UTF-8-decoded text; use `std.bytes.string_of` for the
latter. `string -> bytes` is **not** a valid cast (use `std.bytes.bytes_of`).
Invalid `as` combinations are rejected at compile time.

```frut
var x: int = 42;
var y: double = x as double;
var i: int = 3.9 as int;   // 3
var s: string = x as string;
```

See the [Type System](./Type-System.md#type-conversion) for the details.

### String Interpolation

Double-quoted strings may contain `${...}` expressions. Interpolation becomes
a left-associative chain of ordinary `+` operators; values are not implicitly
converted unless the left operand is a string:

```frut
var name = "Alice";
var age = 30;
println("Name: ${name}, Age: ${age}");
println("next year: ${age + 1}");
```

The first piece determines the result type. A leading text piece makes the
result a string; without it, a leading expression keeps its own type:

```frut
var age = 30;
var a = "age: ${age}";   // string ("age: 30")
var b = "${age}";        // int (30)
// var c = "${age} years"; // Error: int + string
var d = "age: ${age} years"; // string - start with text
```

Put literal text before the first `${...}` when a string result is intended.
Escape `$` as `\$`. In interpolated strings, other backslash pairs in text are
reduced to the escaped character, so use `\\` for a literal backslash. Strings
without interpolation decode `\\`, `\"`, `\n`, `\t`, and `\r`; unknown escapes
keep their backslash.

```frut
println("\${not interpolated}, but ${1 + 2}");
```

Interpolation expressions support calls, indexing, member access, operators,
and parentheses. Struct literals and nested interpolation are not supported
inside them; each `${...}` must contain one expression.

### Arrays

Fixed-length arrays have type `[T; N]`; the length is part of the type and the
literal must match it:

```frut
var fib: [int; 5] = [0, 1, 1, 2, 3];
var pair = ["Hello", "Frut"];      // [string; 2]

println("fib: ${fib[0]} ${fib[4]}"); // indexing
fib[4] = 5;                        // element assignment
println("${fib.len()}");           // built-in len() -> int
```

- **`len()`** is available on every array and returns its length as `int`.
- The empty literal `[]` takes its element type from the expected type
  (`var v: [int; 0] = [];`); without one it is inferred as `[any; 0]`.
- **Bounds are checked at runtime**: reading or writing an index outside
  `0..len` is a runtime error, not a panic or silent wrap.
- `==` compares arrays element-by-element (structurally). Since the length is
  part of the type, only same-length, same-element-type arrays are comparable;
  `NaN` elements use the numeric equality rules described under
  [Equality](./Type-System.md#equality).

### Custom Types

Define record-like types with named fields, construct via literal syntax, and
access fields with dot notation. Field initialization may use the shorthand
`Name { x, y }`, which reads the variables of the same name:

```frut
import std.io.*;

type Example {
    x: int;
    y: int;
}

var e: Example = Example { x: 1, y: 2 };
var f: Example = Example { x, y };   // shorthand when `x`, `y` exist
println("e.x = ${e.x}");
```

### Enums

An `enum` declares a set of variants. A variant may carry a payload of one or
more positional types:

```frut
enum Color {
    Red,
    Green,
    Blue,
}

enum Shape {
    Circle(double),
    Rect(double, double),
}
```

Construct a unit variant as `Enum.Variant`, and a payload variant as a call
`Enum.Variant(args)`:

```frut
var fav: Color = Color.Green;
var s: Shape = Shape.Circle(2.5);
```

Each enum automatically gets:

- `is_Variant(): bool` for every variant (`fav.is_Green()`);
- `payload(): [T; N]` returning the payload as an array.

`payload()` contains only the current variant's payload, so its runtime length
is that variant's arity. Its static type is `[T; N]`, where `N` is the total
payload positions across all variants and `T` is their common type (`any` when
they differ); indexing beyond the runtime length is a bounds error.

```frut
enum Shape { Circle(double), Rect(double, double) }

var r: Shape = Shape.Rect(2.0, 3.0);
println("${r.payload().len()}");   // 2 (the Rect payload)
println("${r.payload()[0]}");

var c: Shape = Shape.Circle(2.0);
println("${c.payload().len()}");   // 1 (the Circle payload)
```

Enums compare equal with `==` when they have the same type name, the same
variant, and equal payloads (see [Equality](./Type-System.md#equality)).

### Generic Types

Types, enums and interfaces can take type parameters:

```frut
type Box<T> {
    value: T;
}

enum Option<T> {
    Some(T),
    None,
}

interface Container<T> {
    func get(self, i: int): T;
}
```

Type arguments are checked at compile time: `Box<int>` is not assignable to
`Box<string>`. When a type argument is not written, it is inferred from the
context:

```frut
var b: Box<int> = Box { value: 42 };   // T := int from the annotation
var c = Box { value: "hi" };            // T := string from the field
```

A type parameter may declare an interface bound, `func f<T: Shape>(...)`.

## Operators

### Arithmetic
- `+` Addition (also string / bytes concatenation)
- `-` Subtraction
- `*` Multiplication
- `/` Division
- `%` Modulus (**integers only**)
- unary `-` Negation, unary `+`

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
- `!` Logical NOT (prefix)

### Precedence and associativity

From **highest** to **lowest** binding; every binary operator is
**left-associative** (including the comparison/equality chains):

| Level | Operators | Associativity |
|---|---|---|
| 1 (highest) | postfix: call `()`, index `[]`, member `.` | left |
| 2 | unary `!`, unary `-`, unary `+` | right (prefix) |
| 3 | `*` `/` `%` | left |
| 4 | `+` `-` | left |
| 5 | `<` `<=` `>` `>=` | left |
| 6 | `==` `!=` | left |
| 7 | `&&` | left |
| 8 (lowest) | `\|\|` | left |

Use parentheses when in doubt; there is no automatic "chained comparison"
semantics - `a < b < c` parses as `(a < b) < c`, and since `a < b` is `bool`,
the outer `<` is a type error.

### Evaluation and operand rules

- **`&&` / `||` are not short-circuiting.** Both operands are evaluated
  before the operator is applied. Do not rely on them to guard a side effect
  or a possibly-failing right operand; use nested `if`/`match` instead.
- **`%`** is defined for `int` only. `double % double` passes the static check
  (both operands numeric and the same type) but is a **runtime error**.
- **`/`** by zero (for both `int` and `double`) is a runtime error.
- **Arithmetic (`-`, `*`, `/`, `%`)** requires both operands to have the same
  numeric type (`int` with `int`, `double` with `double`). Mixing requires an
  explicit cast.
- **`+`**:
  - `int + int` → `int`; `double + double` → `double`;
  - `bytes + bytes` → `bytes` (concatenation);
  - if the **left** operand is `string`, the right operand is converted to text
    and concatenated → `string` (so `"n = " + 42` works);
  - `int + string` (string on the right, non-string on the left) is a **type
    error** - put the string first.
- **`==` / `!=`** require both sides to have the same type and compare values
  structurally (see [Equality](./Type-System.md#equality)).
- **`<`, `<=`, `>`, `>=`** apply to `int`/`double` of the same type only.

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
var i = 0;
while i < 5 {
    println("${i}");
    i = i + 1;
}
```

`break;` exits the innermost `while` loop (there is no `continue` and no `for`
loop; iterate with `while`).

### Match

`match` dispatches on an enum or primitive value. Every arm is
`pattern => body`, where the body is a block or a single statement. The match
must be **exhaustive**, and an arm after a wildcard is reported as unreachable.

```frut
enum Shape {
    Circle(double),
    Rect(double, double),
}

var s: Shape = Shape.Rect(2.0, 3.0);

match s {
    Circle(r) => println("circle: ${r}"),
    Rect(w, h) => println("rect: ${w * h}"),
}
```

Patterns:

- `_` - wildcard;
- literals - `42`, `3.14`, `"red"`, `true`;
- enum variants - `Some(v)`, `Option.Some(v)` (qualified form checks the enum
  name), `None`; payload positions may be a binding (`v`), a literal, or `_`;
- or-patterns at the top level of an arm - `Red | Green => ...`.

```frut
import std.option.*;

var o: Option<int> = Option.Some(5);

match o {
    Some(v) => println("got ${v}"),
    None => println("nothing"),
}

// primitives
match x {
    0 => println("zero"),
    1 | 2 => println("one or two"),
    _ => println("many"),
}
```

**Exhaustiveness** (checked at compile time; a non-exhaustive match is an
error):

- **enum** (including generic enums such as `Option<int>`): every variant must
  be covered, either by name/variant pattern or by a `_`; or-patterns count
  each alternative. Generic enum scrutinees use the applied type's variants.
- **`bool`**: needs both `true` and `false`, or a `_`.
- **`int`, `double`, `string`**: have infinitely many values, so a `_` arm is
  always required.
- Other types (structs, arrays, interfaces, etc.) cannot be matched.

**Bindings**:

- A binding (`v`) is only allowed **inside variant payload positions**; a bare
  binding as a whole pattern (e.g. `v => ...`) is rejected - use `_`.
- Duplicate binding names within one pattern are an error.
- Inside an or-pattern the alternatives must bind the **same names at the same
  payload positions** (`A(x) | B(x)` is fine; `A(x) | B(y)` is not). Bound
  variables are available in the arm body.

**Nested patterns are not supported**: a variant payload argument cannot itself
be a variant pattern or an or-pattern (only a binding, literal, or `_`); such
patterns are reported as `nested enum patterns are not supported yet`.

**Unreachable arms**: once a previous arm is exhaustive (a `_`, or all variants
/ both bools covered), any following arm is an error (`unreachable pattern`).

## Functions

### Declaration
```frut
func add(a: int, b: int): int {
    return a + b;
}
```

The return type annotation is optional: a function without one returns `void`.
`return;` (no value) is allowed in a `void` function.

```frut
import std.io.*;

// Equivalent to `func greet(name: string): void { ... }`
func greet(name: string) {
    println("Hello, " + name);
}
```

### Function Calls
```frut
var result: int = add(5, 3);  // result = 8
```

### Generic Functions

```frut
func identity<T>(x: T): T {
    return x;
}

var i = identity(100);       // T := int
var s = identity<string>("x"); // explicit type argument
```

Type arguments are inferred from the argument types and, when that is not
enough, from the expected type. Explicit type arguments (`f<int>(...)`) take
priority over inference.

### Foreign Functions

`foreign func` declares a function implemented by the host backend. It has a
signature but no body, and ends with `;`:

```frut
foreign func abs(x: int): int;
foreign func sqrt(x: double): double;
```

Hosts register implementations in a `NativeRegistry` (see the [Standard
Library](./Standard-Library.md)).

## Extensions (Methods on types)

You can extend types with methods and associated functions using `ext` blocks.
Methods explicitly take `self` as the first parameter:

```frut
import std.io.*;

type Example { x: int; y: int; }

ext Example {
    func display(self: Example) {
        println("Example { x: ${self.x}, y: ${self.y} }");
    }

    func create(x: int, y: int): Example {
        return Example { x, y };
    }
}

var ex: Example = Example.create(1, 2);
ex.display();
```

Methods declared in an `ext` block apply to user-defined `type` and `enum`
declarations; primitives expose only their [built-in methods](./Type-System.md#built-in-methods).

### `self` is passed by value

`self` is an ordinary parameter passed **by value**. Structs are value types,
so assigning to a field of `self` (`self.value = x`) mutates only the local
copy - the caller's value is **not** changed. There is no `&mut self` /
reference receiver:

```frut
type Box { value: int; }

ext Box {
    func bump(self: Box) {
        self.value = self.value + 1;   // changes the local copy only
    }
}

var b: Box = Box { value: 1 };
b.bump();
println("${b.value}");   // 1, not 2
```

To "mutate", return a new value and reassign it at the call site.

### Methods on Generic Types

An `ext` block on a generic type declares its type parameters the same way as
the type itself. Inside the block, the params are in scope in every method
signature and body:

```frut
type Box<T> {
    value: T;
}

ext Box<T> {
    func new(value: T): Box<T> {
        return Box { value: value };
    }

    func get(self: Box<T>): T {
        return self.value;
    }

    func set(self: Box<T>, x: T): bool {
        self.value = x;
        return true;
    }
}
```

The receiver's type arguments are substituted into the method signature:

```frut
var i: Box<int> = Box.new(42);
i.set(7);                 // OK: T := int (from the receiver)
var s: Box<string> = Box.new("hi");
s.set("bye");             // OK: T := string
// i.set("nope");         // Error: expected int, found string
// var n: string = i.get(); // Error: expected string, found int
```

Type arguments are resolved from explicit arguments first, then the receiver,
call arguments, and finally the expected type. Explicit arguments override the
receiver. The same rules apply to generic enums, interface methods, and calls
from generic functions:

```frut
func wrap<T>(x: T): Box<T> {
    return Box.new(x);
}
```

## Interfaces

An interface lists method signatures (a `self` parameter may be written without
a type). A type implements it with an `ext Type : Interface { ... }` block:

```frut
interface Figure {
    func area(self): double;
    func perimeter(self): double;
}

type Rect { w: double; h: double; }
type Circle { r: double; }

ext Rect : Figure {
    func area(self: Rect): double { return self.w * self.h; }
    func perimeter(self: Rect): double { return 2.0 * (self.w + self.h); }
}

ext Circle : Figure {
    func area(self: Circle): double { return 3.14159 * self.r * self.r; }
    func perimeter(self: Circle): double { return 2.0 * 3.14159 * self.r; }
}

// A value of interface type accepts any implementor.
func describe(s: Figure): string {
    return "area=${s.area()}, perimeter=${s.perimeter()}";
}

var shapes: [Figure; 2] = [Rect { w: 2.0, h: 3.0 }, Circle { r: 1.0 }];
```

A single `ext` block may list several interfaces (`ext Rect : Shape, Sized`),
and a generic type may implement a generic interface
(`ext MyVec<T> : Container<T>`).
