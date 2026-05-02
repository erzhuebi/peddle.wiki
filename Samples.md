# peddle Language Samples (v0.1)

This page shows small examples for the main language components of **peddle**.

peddle is still experimental. Some examples describe intended v0.1 behavior, even if the current compiler implementation does not support every feature yet.

---

## Hello World

```peddle
fn main() {
    print("HELLO WORLD")
}
```

`main` is the program entry point.

---

## Comments

```peddle
fn main() {
    // This is a line comment
    print("HELLO")
}
```

---

## Variables

Variables must be declared at the beginning of a block.

```peddle
fn main() {
    var x: byte
    var y: int

    x = 10
    y = 1000
}
```

Invalid:

```peddle
fn main() {
    var x: byte

    x = 10

    // Not allowed in v0.1:
    var y: byte
}
```

---

## Basic Types

```peddle
fn main() {
    var b: byte
    var c: char
    var flag: bool
    var n: int

    b = 255
    c = 65
    flag = 1
    n = 1234
}
```

Types:

| Type | Meaning |
|---|---|
| `byte` | 8-bit unsigned value |
| `char` | 8-bit character value |
| `bool` | 8-bit boolean, `0` = false, non-zero = true |
| `int` | 16-bit signed integer |

---

## Print

```peddle
fn main() {
    print("HELLO")
}
```

Printing multiple strings:

```peddle
fn main() {
    print("HELLO ")
    print("WORLD")
}
```

Strings are stored as null-terminated `char[]` data.

---

## Arithmetic

```peddle
fn main() {
    var x: byte
    var y: byte
    var z: byte

    x = 10
    y = 3
    z = x + y
    z = x - y
}
```

Current operators:

```text
+
-
```

Planned later:

```text
*
/
%
```

---

## Comparisons

```peddle
fn main() {
    var x: byte

    x = 10

    if x == 10 {
        print("EQUAL")
    }

    if x != 5 {
        print("NOT FIVE")
    }

    if x < 20 {
        print("LOW")
    }

    if x >= 10 {
        print("HIGH ENOUGH")
    }
}
```

Supported comparison operators:

```text
==
!=
<
<=
>
>=
```

---

## If / Else

```peddle
fn main() {
    var x: byte

    x = 3

    if x < 5 {
        print("SMALL")
    } else {
        print("BIG")
    }
}
```

---

## While Loop

```peddle
fn main() {
    var x: byte

    x = 0

    while x < 3 {
        print("LOOP")
        x = x + 1
    }
}
```

---

## Functions

Functions are declared with `fn`.

```peddle
fn add(a: byte, b: byte): byte {
    return a + b
}

fn main() {
    var result: byte

    result = add(1, 2)

    if result == 3 {
        print("OK")
    }
}
```

Rules:

- Parameters are typed.
- Return type is written after `:`.
- Functions without return type return nothing.
- Recursion is not supported in v0.1.

---

## Function Without Return Value

```peddle
fn border(color: byte) {
    poke(53280, color)
}

fn main() {
    border(6)
}
```

---

## Arrays

Arrays have fixed size.

```peddle
fn main() {
    var data: byte[4]

    data[0] = 10
    data[1] = 20
    data[2] = 30
    data[3] = 40
}
```

Array access:

```peddle
fn main() {
    var data: byte[4]
    var x: byte

    data[0] = 42
    x = data[0]
}
```

---

## Strings as char Arrays

Strings are represented as `char[]`.

```peddle
fn main() {
    var text: char[6]

    // Intended behavior:
    text = "HELLO"

    print(text)
}
```

A string needs space for the null terminator:

```text
"HELLO" requires char[6]
```

Memory layout:

```text
H E L L O 0
```

---

## Poke

`poke` writes a byte to a memory address.

```peddle
fn main() {
    // Set C64 border color
    poke(53280, 6)

    // Set C64 background color
    poke(53281, 0)
}
```

---

## Peek

`peek` reads a byte from a memory address.

```peddle
fn main() {
    var color: byte

    color = peek(53280)
}
```

---

## Simple C64 Example

```peddle
fn main() {
    var x: byte

    x = 0

    poke(53280, 6)
    poke(53281, 0)

    while x < 5 {
        print("PEDDLE")
        x = x + 1
    }
}
```

---

## Structs

Struct syntax:

```peddle
struct Point {
    x: byte
    y: byte
}

fn main() {
    var p: Point

    p.x = 10
    p.y = 20
}
```

Struct support is part of the language design, but full code generation may still be incomplete.

---

## Current v0.1 Restrictions

```text
- No heap allocation
- No garbage collector
- No recursion
- Variables must be declared at the beginning of a block
- Arrays have fixed size
- Strings are char arrays
- Struct codegen is still experimental
- int support is still being expanded
```

---

## Minimal Working Program

This is the best smoke test for a compiler build:

```peddle
fn main() {
    print("HELLO WORLD")
}
```

Expected build pipeline:

```bash
go run ./cmd/peddlec -o hello.asm examples/hello.ped
64tass hello.asm -o hello.prg
```
