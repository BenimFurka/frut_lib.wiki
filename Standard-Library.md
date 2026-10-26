# Standard Library

This page is the **portable core contract** of the Frut standard library: the
modules every backend must provide. It pins the **Frut-level API** — module
path, names, parameter and return types, behaviour. Internal implementation
(host primitives, pure Frut, a mix) is up to the backend.

Two backends satisfy the contract if a program that imports only core modules
runs unchanged on both.

## Conventions

- A module path maps to a file: `std/io.ft` -> `std.io`.
- Import a whole module or a single symbol:

  ```frut
  import std.io.*;       // all symbols of the module
  import std.io.print;   // one symbol
  ```

- Primitive types: `int` (64-bit signed), `double` (64-bit IEEE-754), `bool`,
  `string` (UTF-8), `bytes` (raw byte buffer), `void`, and fixed arrays
  `[T; N]`.
- `bytes` is a primitive with built-in methods `len(): int`, `at(i: int): int`,
  `slice(start: int, end: int): bytes`, `+` (concatenation) and `==`. It is not
  part of any module.

## `std.io`

Console output, and input where a backend has a readable stdin.

| Function | Signature | Behaviour |
|---|---|---|
| `print` | `func print(value: string): void` | Writes `value` to stdout, no trailing newline. |
| `println` | `func println(value: string): void` | Writes `value` followed by `"\n"`. |
| `input` | `func input(prompt: string): string` | Writes `prompt`, then reads one line from stdin. |

`input` requires a readable stdin; a backend without one may omit it, and
programs that import it then fail at link time.

## `std.math`

| Function | Signature | Behaviour |
|---|---|---|
| `abs` | `func abs(x: int): int` | Absolute value of an `int`. |
| `min` | `func min(a: int, b: int): int` | Smaller of two `int`s. |
| `max` | `func max(a: int, b: int): int` | Larger of two `int`s. |
| `pow` | `func pow(base: int, exp: int): int` | `base` raised to `exp` (`exp >= 0`). |
| `sqrt` | `func sqrt(x: double): double` | Square root of a `double`. |

## `std.option`

```frut
enum Option<T> {
    Some(T),
    None,
}
```

Construct with `Option.Some(v)` / `Option.None`; test with the generated
`is_Some()` / `is_None()` predicates.

## `std.strings`

Byte-indexed string utilities. `len`, `char_at`, `substring`, `index_of` and
`char_code` operate on byte offsets, not Unicode scalar values.

| Function | Signature | Behaviour |
|---|---|---|
| `len` | `func len(s: string): int` | Length in bytes. |
| `str` | `func str(v: string): string` | String identity / normalisation. |
| `char_at` | `func char_at(s: string, i: int): string` | One-byte substring at `i`. |
| `char_code` | `func char_code(s: string, i: int): int` | Byte value at `i`. |
| `substring` | `func substring(s: string, start: int, end: int): string` | Bytes in `[start, end)`. |
| `str_from_code` | `func str_from_code(code: int): string` | One-byte string from a code. |
| `index_of` | `func index_of(s: string, sub: string): int` | First position of `sub`, or `-1`. |
| `int_str` | `func int_str(v: int): string` | Decimal form, including a leading `-`. |
| `parse_int` | `func parse_int(s: string): int` | Leading `+`/`-`, stops at the first non-digit; `0` if no digits. |
| `starts_with` | `func starts_with(s: string, prefix: string): bool` | Byte-prefix test. |
| `ends_with` | `func ends_with(s: string, suffix: string): bool` | Byte-suffix test. |
| `trim` | `func trim(s: string): string` | Strips leading/trailing spaces, tabs, CR, LF. |
| `is_space` | `func is_space(c: int): bool` | True for space, tab, CR, LF. |

## `std.vec`

```frut
type Vec<T> {
    handle: int;
}

ext Vec<T> {
    func new(): Vec<T>;
    func empty(): Vec<T>;
    func push(self: Vec<T>, x: T): bool;
    func get(self: Vec<T>, i: int): T;
    func set(self: Vec<T>, i: int, x: T): bool;
    func len(self: Vec<T>): int;
    func pop(self: Vec<T>): T;
    func insert(self: Vec<T>, i: int, x: T): bool;
    func remove_at(self: Vec<T>, i: int): bool;
    func clear(self: Vec<T>): bool;
    func free(self: Vec<T>): bool;
}
```

| Method | Behaviour |
|---|---|
| `Vec.new()` | Allocates an empty vector. |
| `Vec.empty()` | `handle = -1`, no allocation; for struct fields before initialisation. |
| `v.push(x)` | Appends `x`. `false` on an invalid handle. |
| `v.get(i)` | Element at `i`. Error on bad handle/index. |
| `v.set(i, x)` | Replaces element at `i`. `false` on bad handle/index. |
| `v.len()` | Element count (`0` on bad handle). |
| `v.pop()` | Removes and returns the last element. Error if empty. |
| `v.insert(i, x)` | Inserts at `i`, shifting the tail right; `i` is clamped to `[0, len]`. |
| `v.remove_at(i)` | Removes at `i`, shifting the tail left. `false` if out of range. Indices after `i` shift. |
| `v.clear()` | Sets length to `0`, keeps the allocation. |
| `v.free()` | Releases the vector; the handle becomes invalid. |

The receiver's type arguments are substituted into the signature
(`v: Vec<int>` binds `T := int`); explicit type arguments work too:
`Vec.new<int>()`.

```frut
import std.vec.*;

var v: Vec<int> = Vec.new();
v.push(42);
var x: int = v.get(0);
var n: int = v.len();
v.free();
```

Semantics:

- Ownership is manual: `v.free()` invalidates the handle; using it afterwards
  is an error.
- `Vec` is passed by value, but the value is a handle – copies reference the
  same storage.
- Type parameter `T` is erased when lowering; the backend stores elements
  untyped. The compile-time checks are what the contract guarantees.

## `std.bytes`

Raw byte buffers and bridges to `string` / `[int]`. Unlike the `std.strings`
primitives, these conversions are byte-exact (no UTF-8 lossy step). File I/O
lives in `std.fs`.

| Function | Signature | Behaviour |
|---|---|---|
| `bytes_of` | `func bytes_of(s: string): bytes` | Bytes of `s`. |
| `string_of` | `func string_of(b: bytes): string` | String from `b`. |
| `byte_of` | `func byte_of(x: int): bytes` | One-byte buffer; `x` in `0..255`. |
| `bytes_empty` | `func bytes_empty(): bytes` | Empty buffer. |
| `bytes_find` | `func bytes_find(b: bytes, sub: bytes, from: int): int` | Position of `sub` at/after `from`, or `-1`. |

## `std.fs`

```frut
type File {
    path: string;
}

ext File {
    func at(path: string): File;
    func read(self: File): string;
    func write(self: File, data: string): bool;
    func read_b(self: File, max_len: int): bytes;
    func write_b(self: File, data: bytes): bool;
}

type Entry {
    name: string;
    size: int;
    is_dir: bool;
}
```

| Method | Behaviour |
|---|---|
| `File.at(path)` | Binds a handle to a path. The file need not exist yet: `write` creates it. |
| `f.read()` | Whole file as a string. Error if it does not exist. |
| `f.write(data)` | Writes data (creating or truncating). `false` on failure. |
| `f.read_b(max_len)` | Reads up to `max_len` bytes, byte-exact. |
| `f.write_b(data)` | Writes bytes, byte-exact. `false` on failure. |

Directory-level operations are free functions:

| Function | Signature | Behaviour |
|---|---|---|
| `list_dir` | `func list_dir(path: string): Vec<Entry>` | Entries of the directory at `path` (`"/"` = root). |
| `create_dir` | `func create_dir(path: string): bool` | Creates a directory (parents must exist). |
| `remove` | `func remove(path: string): bool` | Removes a file or an empty directory. |
| `rename` | `func rename(old: string, new: string): bool` | Renames/moves; `new` must not exist. |

Semantics:

- `File` is a value bound to a path, not an open-file descriptor: two `File`
  values with the same path see the same file, and every call re-opens it.
  There is no position/seek.
- `Entry.name` is local to the directory; join it with the directory path to
  address the entry.
- `list_dir` on a non-existent or non-directory path fails (empty `Vec` or an
  error, per the backend's error policy).

## `std.time`

| Function | Signature | Behaviour |
|---|---|---|
| `sleep` | `func sleep(ms: int): void` | Blocks for at least `ms` milliseconds. |
| `get_ticks` | `func get_ticks(): int` | Monotonic tick counter since boot. |

## `std.process`

Process control. A backend without an OS-level notion of processes (e.g. a
bare-metal target) may omit the module.

| Function | Signature | Behaviour |
|---|---|---|
| `get_pid` | `func get_pid(): int` | PID of the current process. |
| `spawn` | `func spawn(name: string): int` | Starts `name`, returns its PID (`0` on error). |
| `exit` | `func exit(code: int): void` | Terminates the current process. |
| `waitpid` | `func waitpid(pid: int): int` | Blocks until `pid` exits, returns its code (`-1` if not a child). |
| `args` | `func args(): string` | Argument string the process was spawned with (`""` if none). |

## `std.thread`

Threads and mutexes within one process. A single-threaded runtime may omit the
module.

Threads share the process address space but get their own interpreter stack.
Script-level globals are per-thread. A thread entry point has the type
`func(): int` or, via `spawn_with_arg`, `func(int): int`; bound methods cannot
be used as entry points.

| Function | Signature | Behaviour |
|---|---|---|
| `spawn` | `func spawn(f: func(): int, stack_kb: int): int` | Starts `f` in a new thread, returns its tid. `stack_kb = 0` = backend default. |
| `spawn_with_arg` | `func spawn_with_arg(f: func(int): int, arg: int, stack_kb: int): int` | Same, passing `arg` to the single parameter. |
| `join` | `func join(tid: int): int` | Blocks until `tid` exits, returns its exit code. |
| `current_id` | `func current_id(): int` | tid of the calling thread (main thread: tid == pid). |
| `exit` | `func exit(code: int): void` | Terminates the calling thread. |
| `new_mutex` | `func new_mutex(): int` | Creates a mutex, returns an opaque handle. |
| `lock` | `func lock(handle: int): void` | Acquires the mutex (blocks if held). |
| `try_lock` | `func try_lock(handle: int): bool` | Non-blocking acquire. |
| `unlock` | `func unlock(handle: int): void` | Releases the mutex. |

Mutexes are non-owner-checked and valid only within one process.

## Out of scope

Not part of the portable core; expected to grow into separate
libraries/packages over time

- Platform/system modules: `std.syscall`, `std.sysinfo`, `std.types`.
- Networking: `std.net`, `std.inet`, `std.dns`, `std.http`.
- Graphics and windows: `std.gfx`, `std.window`, `std.keys`.
- Terminals and drivers: `std.pty`, `std.drivers`.
- Object-style wrappers: `std.api.*`.

## Conformance

A backend conforms to the core contract if it implements every module above
with the same names, signatures and behaviour, and a program that imports only
core modules runs unchanged on it.
