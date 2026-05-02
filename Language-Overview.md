🎯 Goal

peddle is a small, statically-typed systems language targeting the Commodore 64 (6502).

Design priorities:

- minimal runtime
- predictable memory layout
- small binaries
- fast compilation
- simple compiler implementation

This is not a general-purpose language — it is deliberately constrained to fit the C64.

🧠 Core Design Principles
1. Static & Simple
- all variables are statically allocated
- no dynamic memory allocation
- no garbage collector
2. C-like but reduced
- syntax inspired by C / Go
- fewer features → simpler compiler + smaller code
3. Memory is explicit
- arrays have fixed size
- no resizing
- no hidden allocations
4. Predictable codegen
- no recursion (planned restriction)
- no hidden temporaries (as much as possible)
- 1:1 mapping to 6502 concepts
🧱 Type System
Built-in types
byte   → 8-bit unsigned
char   → 8-bit (ASCII)
bool   → 8-bit (0 / non-zero)
int    → 16-bit signed
Arrays
char[6]
byte[10]
int[4]

Rules:

- fixed size
- stored inline (no pointers)
- index must be byte or int
Strings
"HELLO"

Internally:

char[] with null terminator

Example:

"HELLO" → ['H','E','L','L','O',0]
Structs (parsed + sema, codegen later)
struct Vec2 {
    x: byte
    y: byte
}
🔧 Functions
fn add(a: byte, b: byte): byte {
    return a + b
}

Rules:

- no overloading
- parameters are passed via memory (not stack)
- return value stored in fixed location
📦 Variables
fn main() {
    var x: byte
    var y: int
}

Rule:

ALL variables must be declared at the beginning of a block

This is intentional:

→ simpler compiler
→ static memory layout
🔁 Control Flow
While
while x < 10 {
    x = x + 1
}
If / Else
if x < 10 {
    print("LOW")
} else {
    print("HIGH")
}
📞 Built-in Functions

Currently:

print(string or char[])
poke(addr, value)
peek(addr) → byte
⚙️ Execution Model
- program starts at main()
- no OS abstraction
- direct hardware access via poke/peek
⚠️ Current Limitations
- no recursion
- limited int support in codegen
- no heap
- no function pointers
- struct codegen not implemented yet