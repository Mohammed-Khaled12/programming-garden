
> [!info] C Bridge — Scope & Prerequisites
> **Prep notes before OSTEP.** This is not a ground-up C tutorial—it is a fast, systems-oriented bridge for someone who already knows programming fundamentals and wants to focus strictly on the low-level memory and compiler mechanics C exposes.
>
> 

## 1. Basics

- `#include <stdio.h>` brings in input/output functions.
- `printf("Hello C!");` prints text to stdout.
- scanf("%d", &age); takes inputs "Reads one word"
- scanf("%d %d", &x, &y); multiple inputs
- fgets(name, sizeof(name), stdin); Reads line like `getline()` in C++



## 2. Strings in C

Most modern languages have a built-in `string` type. C does not. A C string is just an **array of `char`** that ends with a null terminator.

```c
const char *msg_from_dax = "You still have 0 users";
```

- A `char` occupies **1 byte**, enough for one character, not a sequence of text.
- To represent text, C places characters **contiguously in memory** and you hold the **address of the first character** in a pointer (`char *`).
- C arrays do not store their own length, so the compiler appends a hidden **null terminator (`'\0'`)** after the last character. Functions like `printf` and `strlen` read until they hit it.

```text
Address:  0x402000  0x402001  0x402002  0x402003  0x402004  0x402005
Value:       'H'       'e'       'l'       'l'       'o'      '\0'
```

**Pointer arithmetic stride:** the pointer's type decides how far `ptr + 1` moves. For `char *` it advances **1 byte**; for `int *` it advances **4 bytes**.

**Gotcha:** `strlen("Hello")` is `5` (does not count `'\0'`), but `sizeof("Hello")` is `6` (does count it).

### Where the literal lives

When you write `const char *msg = "Hello";`, the compiler places the bytes of `"Hello"` in a read-only section of the binary called **`.rodata`**. At load time the OS maps that section into the process's address space with read-only page permissions. The variable `msg` itself is just an 8-byte pointer (on 64-bit) holding that address.

Prefer `const char *` for literals. The literal's type in C is technically `char[]`, so the compiler won't force `const`, but writing to it is undefined behavior (usually a segfault). `const` turns that runtime crash into a compile-time error.

## 3. `char *` vs `char[]` vs heap strings

|   |   |   |   |   |
|---|---|---|---|---|
|Syntax|Where it lives|Page permissions|Mutability|Lifetime|
|`const char *s = "Hi";`|Pointer (8B) on the **stack**; literal bytes in **`.rodata`**|Read-only|**Immutable.** Writing is undefined behavior, typically `SIGSEGV`.|Whole program|
|`char s[] = "Hi";` (inside a function)|The full array (3B) is **copied onto the stack**|Read-write|**Mutable.** Safe to modify in place.|The function's stack frame|
|`char *s = strdup("Hi");`|Pointer (8B) on the stack; bytes on the **heap**|Read-write|**Mutable.** Dynamic size.|Until `free(s)`|

Notes:

- `strdup` is POSIX (standardized in C23), not classic ISO C. It is `malloc` plus copy.
- A `char s[] = "Hi";` declared at file scope or as `static` lives in `.data`, not on the stack.

## 4. What happens under the hood

The steps below describe typical unoptimized x86-64 output (for example `gcc -O0`). With optimizations the compiler may keep the pointer in a register and skip the stack slot entirely.

### 4.1 `const char *msg = "Hello";`

1. **Compile time (data):** the 6 bytes (`'H' 'e' 'l' 'l' 'o' '\0'`) go into `.rodata`.
2. **Compile time (code):** the compiler emits one address-loading instruction (for example `lea` on x86-64) that references the literal. No bytes are copied.
3. **Load time:** the OS loader maps `.rodata` into virtual memory and marks its pages read-only.
4. **Runtime:** the function's prologue reserves stack space (it lowers `rsp`), and the `.rodata` address is stored into the 8-byte slot for `msg`.

### 4.2 `char msg[] = "Hello";`

1. **Compile time (data):** the template bytes are stored in `.rodata`, or for short strings encoded as immediate constants inside instructions.
2. **Compile time (code):** the compiler emits copy instructions (`mov` with immediates, or a `memcpy`) that populate the stack at runtime.
3. **Load time:** `.rodata` is mapped read-only; the stack is read-write.
4. **Runtime:** the stack frame reserves space for the whole array (6 bytes, with alignment) and every character plus `'\0'` is copied in. There is no separate pointer variable. `msg` is effectively just a stack offset known at compile time.

## 5. Traversal and array-to-pointer decay

- **How `printf("%s", msg)` reads a string:** C passes arguments **by value**, so `printf` gets a _copy_ of the pointer, aimed at index `0`. It loops, reading `*ptr` and doing `ptr++` (1 byte per step) until `*ptr == '\0'`. The caller's own pointer is untouched.
- **Array-to-pointer decay:** when you pass a `char[]` to a function, the array name decays into a `char *` pointing at its first element (`&msg[0]`). Inside the callee, the length information is gone: `sizeof(arg)` gives `8` (the pointer size on 64-bit), not the array length. Decay does not happen under `sizeof` or unary `&`, which is why `sizeof(msg)` works in the function that declared the array.

## 6. Which one to use

1. **`const char *`: static read-only text.** Use for literals, format strings, and constant error messages. There is no copying, and `const` makes the compiler catch accidental writes.
2. **`char buffer[N]`: temporary local mutation.** Use on the stack when reading lines (`fgets`) or tokenizing (`strsep`) inside one function. **Never return a local `char[]`:** the stack frame is reclaimed on `return`, so the caller gets a **dangling pointer**.
3. **`malloc` / `calloc` / `strdup`: dynamic heap strings.** Use when the length is unknown at compile time, or when a function must build and return a string that outlives its own frame. Always check for `NULL` after allocating and pair every allocation with `free()`.

## 7. Format specifiers

We have to tell C _how_ each value should be printed using **format specifiers**.

| Specifier | Meaning                                       |
| --------- | --------------------------------------------- |
| `%d`      | decimal integer (`int`)                       |
| `%c`      | character                                     |
| `%f`      | floating-point number                         |
| `%s`      | string (`char *`)                             |
| `%zu`     | `size_t` (for example the result of `sizeof`) |
| `%p`      | pointer address                               |

```c
printf("Hello, %s. You're %d years old.\n", name, age);
```

Reference: [printf on cplusplus.com](https://cplusplus.com/reference/cstdio/printf/)

## 8. `f()` vs `f(void)`

```c
int get_integer(void);   // explicitly: takes NO arguments
int get_integer();       // unspecified arguments (before C23)
```

- **`int get_integer(void);`** is a strict contract: the function takes nothing. Calling `get_integer(5)` is a **compile-time error**.
- **`int get_integer();`** in classic C (C89, C99, C11, C17) does **not** mean "no arguments". It means "the number and types of arguments are unspecified, so don't check". This is a leftover from pre-prototype K&R C, kept for backward compatibility. A call like `get_integer(5)` compiles, and if the definition really takes no parameters, the behavior is undefined.
- **C23 changed this:** empty parentheses now mean `(void)`, like in C++. Don't rely on that yet.

Rule: always write `(void)` when you mean "no parameters".

## 9. `typedef`

`typedef` creates a **type alias**: a new name for an existing type. It does **not** create a new type in memory. It is handled by the compiler at compile time.

### 9.1 Why structs need it in C (unlike C++)

- **C++:** after `struct Coordinate { int x; int y; };`, the name `Coordinate` is a ready-to-use type: `Coordinate p1;`.
- **C:** struct names live in a separate **tag namespace**, so you must keep writing `struct` every time:

```c
struct Coordinate p1;
void move(struct Coordinate *p);
```

`typedef` removes that repetition.

### 9.2 Three common forms

**Form 1: define the struct, then alias it.**

```c
struct Coordinate {
    int x;
    int y;
};

typedef struct Coordinate coordinate_t;

coordinate_t point = {10, 20};
```

**Form 2: anonymous struct plus alias in one statement** (common in Boot.dev).

```c
typedef struct {
    int x;
    int y;
} coordinate_t;
```

The struct has no tag of its own; `coordinate_t` is its only name.

**Form 3: named struct plus alias** (needed for self-referential types: linked lists, trees, and a lot of `xv6` code).

```c
typedef struct Node {
    int data;
    struct Node *next;   // must say "struct Node": node_t isn't defined yet
} node_t;
```

Form 2 can't do this because the alias `node_t` only exists after the closing `}`, so the struct can't refer to itself through it.

### 9.3 Other places you'll see it (OSTEP and `xv6`)

1. **Shorter or portable type names.** `xv6`'s `types.h` is mostly `typedef` lines:
    
    ```c
    typedef unsigned int   uint;
    typedef unsigned short ushort;
    typedef unsigned char  uchar;
    ```
    
      
    Kernel code avoids typing `unsigned int` hundreds of times, and if a type's size must change on another architecture, only one line changes. Standard types like `size_t` work the same way: on x86-64 Linux it is `unsigned long`, but that is platform-specific.
2. **Taming function pointer syntax.** Raw function pointer declarations are hard to read, and you'll need them for signals and threads:
    
    ```c
    typedef void (*sighandler_t)(int);
    ```
    

### 9.4 `typedef` vs `#define`

`#define` is blind text substitution done by the **preprocessor**. `typedef` is understood by the **compiler**. This matters with pointers:

```c
#define INT_PTR int*
INT_PTR a, b;
// expands to: int* a, b;
// a is a pointer, b is a plain int!

typedef int* int_ptr_t;
int_ptr_t a, b;
// both a and b are int*
```

**Convention:** `typedef` names often end in `_t` (`coordinate_t`, `node_t`) to mark them as types. Note that POSIX reserves the `_t` suffix, which is fine in your own program but worth avoiding in libraries.

## 10. Struct memory layout and padding

Structs are stored **contiguously**, one field after another, in declaration order.

```c
typedef struct Coordinate {
    int x;
    int y;
    int z;
} coordinate_t;
```

Assuming `int` is 4 bytes, the layout of `coordinate_t` is 12 bytes with no gaps:

![[Pasted image 20261116114707.png]]

### 10.1 Alignment and padding

Now a struct with mixed sizes:

```c
typedef struct {
    char   first_initial;   // 1 byte
    int    age;             // 4 bytes
    double height;          // 8 bytes
} human_t;
```

The fields add up to `1 + 4 + 8 = 13` bytes, but `sizeof(human_t)` is **16**. Here is why.

**The mental model.** Picture memory as shelves. The CPU wants to fetch a value in one grab, so a value should not straddle a shelf boundary. If it does, the CPU needs extra memory accesses (and on some architectures a misaligned access faults outright). Compilers prevent this with **alignment**:

- Each field must start at an offset that is a **multiple of its own alignment**. On x86-64, a primitive's alignment equals its size: `char` 1, `int` 4, `double` 8, pointers 8.
- The compiler inserts unused bytes, **padding**, to satisfy that rule.
- The whole struct's alignment is the largest field alignment, and `sizeof` is rounded up to a multiple of it (**trailing padding**).

Laying out `human_t` step by step:

|   |   |   |   |
|---|---|---|---|
|Field|Offset|Size|Why|
|`first_initial`|0|1|starts at 0|
|_padding_|1–3|3|`age` needs a multiple of 4|
|`age`|4|4|splitting it across two rows would need two memory reads|
|`height`|8|8|already a multiple of 8, so no padding|
|**Total**||**16**|13 bytes of data + 3 bytes of padding|

Shelf view (4-byte rows):

```text
Row 1: [ first_initial (1B) |      padding (3B)      ]
Row 2: [                  age (4B)                  ]
Row 3: [            height, first half (4B)            ]
Row 4: [            height, second half (4B)           ]
```

![[Pasted image 20261116115237.png]]

### 10.2 Field order matters

There are many compiler-specific rules and heuristics, but the oversimplified version is:

1. Fields are laid out contiguously, in the order you declare them.
2. Struct size depends on that order, because padding depends on it.

C aims to give tight control over memory, so controlling layout is a feature, not a bug. What you _think_ the computer does can differ from what it actually does (compilers, hardware, optimizations, and plain mistakes), but C lets you dig in and check for your specific compiler and architecture.

**Rule of thumb:** order fields from **largest to smallest** to minimize padding.

```c
typedef struct { char a; double b; char c; } bad_t;   // 24 bytes
// a@0, padding 1-7, b@8, c@16, trailing padding 17-23

typedef struct { double b; char a; char c; } good_t;  // 16 bytes
// b@0, a@8, c@9, trailing padding 10-15
```

Two caveats:

- Reordering doesn't always help. `human_t` as `{ double, int, char }` still comes to 16 bytes, because 13 bytes of data are rounded up by trailing padding to a multiple of 8.
- Trailing padding matters for **arrays of structs**: each element must start correctly aligned, so the padding is paid per element.

### 10.3 Verify it yourself

Don't trust mental math; ask the compiler:

```c
#include <stdio.h>
#include <stddef.h>   // offsetof

printf("size   = %zu\n", sizeof(human_t));
printf("age @ %zu\n",   offsetof(human_t, age));
printf("height @ %zu\n", offsetof(human_t, height));
```

To remove padding deliberately (for example for wire formats or hardware registers), compilers offer `__attribute__((packed))` or `#pragma pack`, at the cost of misaligned access.


## 11. Unions

A `union` looks like a `struct` in syntax, but allocates memory in the exact opposite way: instead of placing fields sequentially one after another, **all members of a `union` share the exact same starting memory address** (overlapping memory).

- A `struct` reserves enough space to hold **all** fields simultaneously (`AND`).
- A `union` reserves enough space to hold only **one** member at a time (`OR`).
- `sizeof(union)` equals the size of its **largest member**, rounded up to a multiple of the strictest alignment requirement among its members (the same trailing padding rule from section 10.1).

```C
struct S {
    char   c;    // offset 0 (+ 3 bytes padding)
    int    i;    // offset 4
    double d;    // offset 8
};               // sizeof(struct S) = 16 bytes

union U {
    char   c;    // offset 0
    int    i;    // offset 0
    double d;    // offset 0
};               // sizeof(union U) = 8 bytes (size of largest member: double)
```


Memory layout comparison:
```Plaintext
struct S (16 bytes — separate slots):
[ c | pad |      i (4B)      |           d (8B)           ]
0   1     4                  8                            15

union U (8 bytes — the same 8 bytes viewed 3 ways):
[                         d (8B)                          ]
[         i (4B)         ]
[ c ]
0   1                    4                                7
```

- **Gotcha (Overwriting & Blindness):** Writing to `u.d` populates all 8 bytes. If you subsequently write to `u.i`, you overwrite the first 4 bytes of `u.d` and corrupt its value. A `union` only holds **one valid value at any instant**, and C does not track which member was written last.
    
- **Alignment still applies:** If a `union` contains `char buf[5]` (5 bytes, alignment 1) and `int x` (4 bytes, alignment 4), `sizeof` is **8 bytes**, not 5—rounded up to match the `int` alignment.
    

### 11.1 Tagged Unions (Discriminated Unions)

Because a raw `union` is "blind" to its active type, systems code almost always wraps a `union` inside a `struct` alongside an `enum` tag that records which field is currently valid. This pattern is called a **tagged union** (or **sum type**).

```C
typedef enum {
    TYPE_INT,
    TYPE_FLOAT,
    TYPE_STRING
} value_type_t;

typedef struct {
    value_type_t type;       // tag: tracks which union member is active
    union {
        int   as_int;
        float as_float;
        char *as_string;
    } data;                  // payload: 8 bytes (size of char *)
} dynamic_val_t;
```

- **Why this matters:** Without a `union`, representing a dynamic value (like an object in Python, JSON, or the `Snek` runtime) would waste space storing an `int`, `float`, and `char *` side by side. With a tagged union, `dynamic_val_t` takes `4 bytes (tag) + 4 bytes (padding) + 8 bytes (union) = 16 bytes` total regardless of how many variants you add.
    
- **Rule of thumb:** Always check `val.type` before reading `val.data.<member>`, and update `val.type` every time you write a new variant.

### 11.2 Type Punning & Systems Use Cases

Beyond saving memory, unions let you inspect the **exact same raw bytes** through different type lenses without copying data or violating strict aliasing rules.

1. **Type punning (Networking & Endianness):** In C (C99/C11+), reading a different union member than the one last written is explicitly allowed for inspecting raw byte representations (unlike C++, where it is undefined behavior).
```C
#include <stdint.h>

typedef union {
    uint32_t full_ip;      // view as a single 32-bit integer
    uint8_t  octets[4];    // view as 4 individual bytes
} ipv4_t;

ipv4_t addr;
addr.full_ip = 0xC0A80101; // access individual bytes via addr.octets[0..3]
```

2. **OS Kernel & Syscall Interfaces:** Linux system calls use unions to pass flexible user context into the kernel without bloating kernel structures. For example, `epoll_data_t` lets you attach either a file descriptor (`int fd`) or a pointer to a connection struct (`void *ptr`) in the same 8-byte slot:
```C
typedef union epoll_data {
    void    *ptr;
    int      fd;
    uint32_t u32;
    uint64_t u64;
} epoll_data_t;
```

## 12. Stack vs. Heap & Dynamic Memory

Both the stack and the heap live in the same physical DRAM; the difference lies in **who manages the virtual memory pages, how allocation/deallocation works, and object lifetime**.

--> PLZ REVIEW THIS NOTE FIRST [[It's ALL about Memory]]

---

### 12.1 Process Virtual Address Space

When Linux loads a C binary, the kernel gives the process a private virtual address space laid out as follows:

```text
0xFFFFFFFFFFFFFFFF  +---------------------------+
                    |       Kernel Space        |  (unaccessible from user space — Ring 0)
0x00007FFFFFFFFFFF  +---------------------------+
                    |           Stack           |  <-- grows downward (lower addresses)
                    |             |             |
                    |             v             |
                    |                           |
                    |    (unmapped virtual gap) |
                    |                           |
                    |             ^             |
                    |             |             |
                    |           Heap            |  <-- grows upward (higher addresses)
                    +---------------------------+
                    |    .bss (uninitialized)   |  (globals/statics zero-filled)
                    +---------------------------+
                    |    .data (initialized)    |  (globals/statics with values)
                    +---------------------------+
                    |    .rodata (read-only)    |  (string literals like "Hello")
                    +---------------------------+
                    |    .text (machine code)   |  (executable instructions, r-x)
0x0000000000400000  +---------------------------+

```

The stack starts near the top and grows downward; the heap starts above `.bss` and grows upward, leaving a large unmapped gap so they do not collide.

---

### 12.2 The Stack (Automatic Memory)

The stack is a fast **LIFO (Last-In, First-Out)** region managed automatically by the compiler and CPU.

* **How it works:** On x86-64, the `rsp` register (Stack Pointer) tracks the current top of the stack. Calling a function pushes a **stack frame** containing the return address, arguments, and local variables.
* **Why it is fast:** Allocation and cleanup take a single CPU instruction (`sub rsp, N` on entry; `add rsp, N` on `return`). Memory is **not** zeroed on return—`rsp` simply moves back and subsequent calls overwrite old bytes.

```c
void calculate(int a) {
    int b = a * 2;     // allocated in calculate's stack frame
    char c = 'X';      // allocated next to b
}                      // rsp resets on return; b and c are dead

int main(void) {
    int x = 10;        // allocated in main's stack frame
    calculate(x);
    return 0;
}

```

**Limitations of the stack:**

1. **Small fixed size:** Typically **8 MB** on Linux (`ulimit -s`). Deep recursion or huge local arrays (`int arr[5000000];`) push `rsp` past the stack boundary into an unmapped **guard page**, triggering `SIGSEGV` (stack overflow).
2. **Compile-time size:** Sizes must be known at compile time (avoid C99 Variable-Length Arrays `int arr[n];`, as overflow cannot be caught).
3. **Scope-bound lifetime:** Local variables vanish when the function returns. Returning `&local_var` yields a dangling pointer.

---

### 12.3 The Heap & Dynamic Allocation API (`<stdlib.h>`)

The heap is a large pool for **runtime-sized** allocations that persist until you explicitly release them. C has no garbage collector; you manage heap memory manually through four functions:

| Function | Behavior |
| --- | --- |
| `void *malloc(size_t size)` | Allocates `size` contiguous bytes. Memory is **uninitialized** (contains garbage values). Returns `NULL` on failure. |
| `void *calloc(size_t n, size_t size)` | Allocates `n * size` bytes, **zero-initializes (`0x00`)** every byte, and guards against `n * size` integer overflow. |
| `void *realloc(void *ptr, size_t new_size)` | Resizes an existing allocation. Extends in place if adjacent space is free; otherwise allocates a new block, copies old bytes, frees the old block, and returns the new pointer. |
| `void free(void *ptr)` | Releases a heap block back to the allocator. `free(NULL)` is a safe no-op. |

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int n = 5;
    // Use sizeof(*arr) so changing the pointer type automatically updates the size
    int *arr = malloc(n * sizeof(*arr));
    if (arr == NULL) {
        perror("malloc failed");
        return 1;
    }

    for (int i = 0; i < n; i++) {
        arr[i] = (i + 1) * 10;
    }

    // Safe realloc pattern: never assign directly back to arr
    int *temp = realloc(arr, 10 * sizeof(*arr));
    if (temp == NULL) {
        free(arr);   // original block is still intact and must be freed
        return 1;
    }
    arr = temp;

    free(arr);
    arr = NULL;      // prevent accidental use-after-free
    return 0;
}

```

* **Gotcha (`realloc`):** Writing `arr = realloc(arr, new_size);` overwrites your only pointer with `NULL` if allocation fails, leaking the original block. Always assign to a `temp` pointer first.

---

### 12.4 Under the Hood (`glibc`, `brk`/`mmap`, and Block Headers)

`malloc` is a user-space library function (`ptmalloc` in `glibc` on Linux), **not** a system call. Calling the kernel for every small allocation would incur heavy context-switch overhead, so the allocator requests memory in bulk and manages sub-allocations itself:

1. **Bulk kernel requests:**
* **`brk()` / `sbrk()`:** Moves the heap's upper boundary (the *program break*) upward to grab chunks (e.g., 132 KB) for small and medium allocations.
* **`mmap()`:** Maps independent anonymous virtual pages for large allocations (typically $\ge 128\text{ KB}$ on Linux) so `free()` can return them directly to the OS via `munmap()` without fragmenting the main heap.


2. **Splitting & Free Lists:** `glibc` slices large chunks to satisfy `malloc()` calls and tracks released chunks in linked **free lists (bins)**, splitting free blocks and merging adjacent free blocks (**coalescing**).
3. **How `free(ptr)` knows how many bytes to free:** The allocator reserves extra bytes right before the pointer it returns and stores a hidden **metadata header** containing the block size and status flags:

```text
Actual heap allocation:
+------------------------+------------------------------------+
|  Header (Metadata)     |        User Data (24 Bytes)        |
|  Size = 32 | Flags     |  [0] [1] [2] ...             [23]  |
+------------------------+------------------------------------+
                         ^
                         |
               Pointer returned by malloc() (ptr)

```

When `free(ptr)` runs, it steps backward (`ptr - sizeof(header)`), reads the block size, and marks the chunk free.

---

### 12.5 Stack vs. Heap Summary

| Aspect | Stack | Heap |
| --- | --- | --- |
| **Management** | Automatic (compiler + CPU) | Manual (`malloc` / `free`) |
| **Speed** | Very fast (single `rsp` register adjustment) | Slower (free-list search, metadata, occasional syscalls) |
| **Max size** | Small and fixed (~8 MB on Linux) | Large (bounded by system RAM + swap) |
| **Size resolution** | Known at compile time | Determined dynamically at runtime |
| **Lifetime** | Ends when function/scope exits | Persists until `free()` or process exit |
| **Fragmentation** | None (strict LIFO order) | Subject to external/internal fragmentation |
| **Cross-function sharing** | Unsafe to return local addresses | Designed for passing pointers across functions |

---

### 12.6 The 5 Deadly C Memory Bugs

1. **Memory leak:** Allocating with `malloc`/`calloc` and losing the pointer or forgetting `free()`. Fatal for long-running servers (triggers the Linux OOM killer)
2. **Dangling pointer / Use-After-Free (UAF):** Reading or writing through a pointer after calling `free(ptr)`, or returning the address of a local stack variable.
3. **Double free:** Calling `free(ptr)` twice on the same address, corrupting allocator free lists and crashing the process.
4. **Heap buffer overflow:** Writing past the end of an allocated buffer, overwriting the hidden allocator header of the adjacent heap block and causing a delayed crash on a future `malloc`/`free`.
5. **NULL dereference:** Failing to check `if (ptr == NULL)` after allocation and dereferencing `NULL` (`SIGSEGV`).

* **Tooling tip:** Compile with AddressSanitizer during development to catch leaks, buffer overflows, and use-after-free bugs immediately with exact line numbers:
```bash
gcc -g -fsanitize=address main.c -o app
```



## 13. Advanced Pointers

On a 64-bit system, every pointer—regardless of type or indirection depth—is still an **8-byte virtual address**. What changes across these three constructs is how the compiler interprets that address, how many dereferences it emits, and whether type/stride metadata is preserved or stripped.
### 13.1 Pointer to Pointer (`T **`)

A standard pointer (`int *p`) stores the address of a value. 
A **pointer to a pointer** (`int **pp`) stores the address of another pointer variable.

```Plaintext
Variable:       pp                  p                   x
Address:     0x3000              0x2000              0x1000
Value:     [ 0x2000 ]  -------> [ 0x1000 ]  -------> [   42   ]
Type:        int **              int *                int
```

- `pp` evaluates to `0x2000` (the address of `p`).
    
- `*pp` evaluates to `0x1000` (the value stored in `p`, i.e., the address of `x`).
    
- `**pp` evaluates to `42` (the value of `x`).

**Primary Systems Use Cases:**

1. **Mutating a caller's pointer (out-parameters):** Because C passes all arguments by value, passing `int *p` to a function only passes a copy of the address. To make a function allocate memory and update the caller's pointer variable itself, pass `&p` (`int **`):

```C
#include <stdlib.h>

void allocate_int(int **pp, int val) {
    *pp = malloc(sizeof(**pp));   // updates the caller's pointer
    if (*pp != NULL) {
        **pp = val;               // writes into the newly allocated heap slot
    }
}

int main(void) {
    int *p = NULL;
    allocate_int(&p, 99);
    free(p);
    return 0;
}
```

_(Standard library functions like `getline(&lineptr, &n, stdin)` and `strtol(str, &endptr, 10)` rely on this exact pattern)._

2. **Dynamic 2D / jagged arrays:** Allocating an array of row pointers on the heap (`int **matrix = malloc(rows * sizeof(*matrix));`), where each `matrix[i]` points to its own independently allocated row.
### 13.2 Array of Pointers (`T *arr[N]`)

Unlike a standard array (`int nums[3]`) that stores values contiguously, an **array of pointers** stores contiguous 8-byte memory addresses, each pointing to a separate location.
```C
const char *langs[3] = {"C", "Python", "Rust"};
```

```Plaintext
Stack (contiguous array of 3 pointers = 24 bytes):
+--------------------+--------------------+--------------------+
| langs[0]: 0x401000 | langs[1]: 0x401002 | langs[2]: 0x401009 |
+---------|----------+---------|----------+---------|----------+
          |                    |                    |
          v                    v                    v
.rodata: ['C','\0']    ['P','y','t','h','o','n','\0']   ['R','u','s','t','\0']
```

- **Why this matters (Jagged strings):** A 2D char array like `char langs[3][20]` wastes space padding short strings to 20 bytes (`60 bytes` total). An array of `char *` lets each string occupy only its exact length.

- **OS entry point (`argv`):** In `int main(int argc, char *argv[])`, the kernel places command-line argument strings on the stack and passes `argv` as an array of `char *`. When passed into another function, `argv` decays to `char **`.

- **Operator precedence gotcha:** `[]` binds tighter than `*`:
    
    - `int *arr[5];` $\rightarrow$ **array** of 5 pointers to `int` (`40 bytes`).
        
    - `int (*ptr)[5];` $\rightarrow$ single **pointer** (`8 bytes`) to an array of 5 `int`s.
        

### 13.3 Void Pointers (`void *`)

A `void *` is a **type-erased (generic) pointer**: it holds a raw memory address without any associated data type or byte width.

**Two strict compiler rules:**
1. **No direct dereferencing:** `*vp` is a compile-time error because the compiler does not know how many bytes to load (`1`, `4`, or `8`) or how to interpret the bits. Cast to a concrete pointer type first:

```C
int x = 10;
void *vp = &x;

// printf("%d\n", *vp);        // compile-time error
printf("%d\n", *(int *)vp);    // valid: cast to int * before dereferencing
```

2. **No standard pointer arithmetic:** `vp + 1` is invalid in standard ISO C because `sizeof(void)` is undefined. To step byte-by-byte through raw memory, cast to `char *` or `uint8_t *` first. _(Note: GCC allows `vp + 1` as a non-standard 1-byte extension, which should be avoided for portability)._

**Primary Systems Use Cases:**

- **Raw memory APIs:** `malloc`, `calloc`, `memcpy`, and `memset` operate on untyped bytes and use `void *`. In C (unlike C++), `void *` implicitly converts to and from any object pointer type without requiring an explicit cast.

- **Generic data structures and callbacks:** Since C lacks templates/generics, libraries use `void *` to stay type-agnostic (e.g., `qsort` passes `const void *a, const void *b` to your comparator function, and generic linked lists/hash tables store `void *data` payloads).

### 13.4 Quick Comparison

| **Syntax**  | **What It Holds**                | **Dereferencing / Indexing**              | **Common Use Case**                                       |
| ----------- | -------------------------------- | ----------------------------------------- | --------------------------------------------------------- |
| `T **`      | Address of a `T *` pointer       | `*pp` gives `T *`; `**pp` gives `T`       | Modifying a pointer inside a function; dynamic 2D arrays  |
| `T *arr[N]` | Contiguous array of `N` pointers | `arr[i]` gives `T *`; `*arr[i]` gives `T` | Jagged string tables; `argv` CLI arguments                |
| `void *`    | Untyped raw address              | Must cast `*(T *)vp` first                | `malloc`/`memcpy`; generic containers & `qsort` callbacks |

## 14. Compilation & Memory Debugging Toolchain

When working outside an IDE, building and verifying C systems code relies on chaining the compiler, shell control operators, and dynamic memory instrumentation in a single pipeline:

```Bash
gcc -Wall -Wextra -g -o m m.c && valgrind --leak-check=full ./m
```

### 14.1 `gcc` Compilation Pipeline & Flags

`gcc` is a compiler driver that passes `m.c` through four stages to produce an ELF executable: **preprocessor** (`cpp`, expands `#include` and macros) $\rightarrow$ **compiler** (`cc1`, emits assembly) $\rightarrow$ **assembler** (`as`, emits `.o` machine code) $\rightarrow$ **linker** (`ld`, links against `libc`).
[[CPP Headers#📚 C++ Libraries & Headers |LOOK HERE]]

|**Flag / Token**|**Purpose**|
|---|---|
|`-Wall`|Enables common compiler warnings (unused variables, uninitialized reads, `printf` format mismatches) even when syntax is valid.|
|`-Wextra`|Enables additional strict warnings omitted by `-Wall` (signed/unsigned comparisons, unused function parameters).|
|`-g`|Embeds **DWARF** debug metadata into the binary, mapping machine-code instruction addresses back to source filenames, functions, and line numbers.|
|`-o m`|Sets the output executable name to `m` (without `-o`, `gcc` defaults to `a.out`).|
|`m.c`|Input C source file.|

- **Why `-g` matters:** The CPU only sees raw virtual addresses (e.g., `0x401149`). Without `-g`, Valgrind and GDB can only report raw hex addresses; with `-g`, they report the exact file and line number where a leak or crash occurred.
    

### 14.2 Shell Chaining (`&&`) & Exit Status

Every Linux process returns an integer **exit status** to the parent shell upon termination (`0` indicates success; any non-zero value indicates failure, matching `return 0;` vs `return 1;` in `main`).

- **`&&` (conditional execution):** Runs the right-hand command **only if** the left-hand command exits with status `0`. If `gcc` fails due to a syntax error, `&&` aborts the pipeline so `valgrind` does not run against a stale binary from an earlier build.
    
- **Gotcha (`&&` vs `;`):** Using `;` instead of `&&` runs the second command unconditionally, even if compilation failed.
    

### 14.3 `valgrind` (Memcheck) & Execution (`./m`)

- **How Valgrind works under the hood:** Valgrind's default tool (**Memcheck**) uses dynamic binary instrumentation—it runs your binary inside a **synthetic CPU** and maintains **shadow memory** that tracks the state of every single byte (whether it was allocated, initialized, or freed). It also intercepts `malloc`, `calloc`, `realloc`, and `free` to record allocation call stacks. _(Because every instruction is instrumented, programs run ~10–20x slower under Valgrind)._
    
- **`--leak-check=full`:** Forces Valgrind to print complete stack traces (resolved via `-g` debug info) for each leaked block rather than just a summary byte count:
    
    - **Definitely lost:** Heap memory was allocated, and no pointer in the program still references it (true leak).
        
    - **Still reachable:** A valid pointer still exists when `main` returns, but `free()` was never called before process exit.
        
- **`./m`:** Executes `m` from the current directory (`.`). Linux omits `.` from `$PATH` by default so binaries in the working directory cannot accidentally shadow system commands.

## 15. Command-Line Arguments & File I/O

Systems utilities communicate with the shell and kernel through command-line arguments injected onto the process stack at startup and buffered `FILE` streams backed by kernel file descriptors.

### 15.1 Command-Line Arguments (`argc` & `argv`)

To accept command-line arguments, `main` uses the standard two-parameter signature:

```C
int main(int argc, char *argv[])   // char **argv is identical due to pointer decay
```

- **`argc` (Argument Count):** Number of whitespace-delimited tokens passed on the command line, **including the program name itself** (`argc` is always $\ge 1$).
- **`argv` (Argument Vector):** A null-terminated array of `char *` pointers (`argv[argc] == NULL` is guaranteed by the C standard), where `argv[0]` is the invocation name and `argv[1 .. argc - 1]` are the user arguments.

**Under the hood (`execve` & Process Stack):** When you run `./wcat a.txt b.txt`, the shell splits the input into tokens and calls the `execve()` system call. Before entering `main`, the Linux kernel copies the raw argument strings to the top of the new process's stack, builds the `argv` pointer table beneath them, and loads `argc` (`rdi`) and `argv` (`rsi`) into CPU registers:

```Plaintext
High Addresses (Top of Stack)
+---------------------------------------------------+
| "./wcat\0" | "a.txt\0" | "b.txt\0"                |  <-- actual string bytes
+---------------------------------------------------+
| argv[0] | argv[1] | argv[2] | argv[3] (NULL)      |  <-- array of 8-byte char* pointers
+---------------------------------------------------+
     |         |         |
     +---------+---------+---> point up into the string bytes above
```

- **Gotcha (Parsing numbers):** Every element in `argv` is a string (`char *`). To convert an argument to an integer, use `strtol()` rather than `atoi()` (which has undefined behavior on overflow and cannot distinguish `"0"` from invalid text).

### 15.2 Buffered File Streams (`<stdio.h>`)

C standard I/O wraps low-level OS **file descriptors** (small integers managed by the kernel: `0 = stdin`, `1 = stdout`, `2 = stderr`, `3+ = opened files`) inside an opaque user-space `FILE` struct.

- **Why `FILE *` exists:** Invoking a `read()` or `write()` system call for every single byte is expensive due to user/kernel mode switches. `libc` attaches a user-space memory buffer (typically 4 KB) to each `FILE` struct to read and write chunks in bulk.
    

|**Function**|**Behavior**|
|---|---|
|`FILE *fopen(const char *path, const char *mode)`|Opens `path` via the `openat()` syscall and returns an initialized `FILE *`, or `NULL` on failure (setting `errno`).|
|`char *fgets(char *buf, int size, FILE *fp)`|Reads up to `size - 1` bytes from `fp`, stopping early after `'\n'` (which is preserved in `buf`) or `EOF`, and appends `'\0'`. Returns `NULL` on `EOF` or error.|
|`int fprintf(FILE *fp, const char *fmt, ...)`|Formatted write to any stream (`stdout`, `stderr`, or an opened file).|
|`int fclose(FILE *fp)`|Flushes any buffered output, frees the `FILE` struct's internal buffer, and invokes `close()` to release the kernel file descriptor.|

**Common `fopen` Modes:**

| **Mode**        | **Meaning**             | **If File Exists**                                | **If File Does Not Exist** |
| --------------- | ----------------------- | ------------------------------------------------- | -------------------------- |
| `"r"`           | Read text               | Opens at byte 0                                   | Fails (`NULL`)             |
| `"w"`           | Write text              | **Truncates to 0 bytes**                          | Creates new file           |
| `"a"`           | Append text             | Writes at end of file                             | Creates new file           |
| `"rb"` / `"wb"` | Read / write raw binary | Same as `"r"` / `"w"` without newline translation | Same as `"r"` / `"w"`      |

### 15.3 Reading Files Safely & Error Handling

```C
#include <stdio.h>
#include <stdlib.h>

int main(int argc, char *argv[]) {
    if (argc == 1) {
        return 0;
    }

    char buffer[4096];

    for (int i = 1; i < argc; i++) {
        FILE *fp = fopen(argv[i], "r");
        if (fp == NULL) {
            perror("fopen");   // prints "fopen: No such file or directory" to stderr
            return 1;          // non-zero exit status signals failure to the shell
        }

        while (fgets(buffer, sizeof(buffer), fp) != NULL) {
            printf("%s", buffer);   // do NOT add '\n': buffer already retains it
        }

        fclose(fp);   // release kernel file descriptor before opening the next file
    }

    return 0;
}
```

**Systems Rules & Gotchas:**

1. **Lines longer than `buffer`:** If a file line has 10,000 characters and `buffer` is 4,096 bytes, `fgets` reads the first 4,095 bytes without a newline, `printf("%s", buffer)` prints them without adding a break, and the next loop iteration continues seamlessly from byte 4,095.
    
2. **File descriptor leaks:** Every open `FILE *` consumes a slot in the kernel's per-process file descriptor table (default soft limit is 1,024 on Linux, visible via `ulimit -n`). Always call `fclose(fp)` inside the loop once done with each file.
    
3. **`stdout` vs. `stderr`:** Write normal program output to `stdout` (`printf`) and error diagnostics to `stderr` (`fprintf(stderr, ...)` or `perror(...)`) so error text does not corrupt downstream shell pipes (`./prog | grep ...`), unless a specification explicitly mandates `stdout`.