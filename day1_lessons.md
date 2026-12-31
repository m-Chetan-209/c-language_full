# C Day 1: Memory map, Variables basic, POINTERS and Swapping program.

## Memory map: Types of data storage

| Address | Memory area | What goes there |
|---|---|---|
| Lower ⬇ | Code | functions |
| | Static memory | global variables etc. |
| | Free store (**heap**) | data allocated and freed with `malloc` / `free` |
| | *free space* | ⬆ the stack grows in this direction |
| Higher | Automatic memory (**stack**) | automatic (local) variables |

*The location of each memory area may differ depending on the compiler implementation.*

---

## Memory map in a C program

```c
#include <stdlib.h>

int x = 10;
int y = 20;

void func(void) {
    // ...
}

int main(void) {
    int i = 123;
    int *p;

    p = malloc(sizeof *p);      // ask for space for one int on the heap
    if (p == NULL) return 1;    // stop if there's no memory

    *p = 456;
    // ...

    free(p);                    // give the memory back
    return 0;
}
```

| Address | Contents | Area |
|---|---|---|
| `0x138f4` | `func()`'s code | Code |
| `0x13910` | `main()`'s code | Code |
| `0x29840` | `x` (10) | Static memory |
| `0x29844` | `y` (20) | Static memory |
| `0x299b0` | 456 | Heap |
| | ⬆ *stack grows this way* | |
| `0xefffa98` | `p` (`0x299b0`) | Stack |
| `0xefffa9c` | `i` (123) | Stack |

*These addresses are examples. Actual addresses depend on the program and compiler.*

---

# Lesson 1: A variable is a box in memory

Memory is a long row of numbered bytes. A variable is a box made of some of those bytes. It has a **type**, a **size**, a **value** and an **address** (where it sits).

```c
#include <stdio.h>

int main(void) {
    int age = 20;

    printf("value: %d\n", age);
    printf("size: %zu\n", sizeof age);
    printf("address: %p\n", (void *)&age);
    return 0;
}
```

| Code | Meaning |
|---|---|
| `#include <stdio.h>` | lets you use `printf` |
| `int main(void)` | where the program starts |
| `int age = 20;` | a box for a whole number, holding 20 |
| `%d`, `%zu`, `%p` | blanks for a number, a size and an address |
| `&age` | "the address of age" |
| `;` and `{ }` | `;` ends a statement, and `{ }` groups them |

Save, then run:

```bash
gcc -g -Wall -Wextra lesson1.c -o lesson1 && ./lesson1
```

**Output** (your address will differ):

```text
value: 20
size: 4
address: 0x7ffc0eded084
```

---

### The blanks in `printf`

`%d`, `%zu`, `%p` are blanks to be filled. In Python you write `f"value: {age}"`. C's `printf` needs a blank and what kind of thing goes in it:

| Blank | For | In your code |
|---|---|---|
| `%d` | an `int` | `age` |
| `%zu` | a size | `sizeof age` |
| `%p` | an address | `&age` |

The values after the comma fill the blanks in order. `\n` means new line. Use the wrong blank and you get a warning, and possibly garbage output.

### `&` gives the address

The address comes from `&`, not from `(void *)`.

- `&age` means "where `age` lives". Its type is `int *`, "address of an `int`".
- `(void *)` relabels it as a plain address with no type attached, which is what `%p` expects. The location stays the same.

`(int *)&age` changes nothing: `&age` is already an `int *`. You'd see the address as usual. Strictly, the C standard wants a `void *` for `%p`, so `(void *)` is the correct habit, though on your machine both behave the same.

### `return 0` and `&&`

`return 0` is your program's report to whoever ran it: 0 means success, anything else means something went wrong. That's why `&&` works: it runs `./lesson1` only if `gcc` reported 0.

`&&` means "and then, only if that worked."

```bash
gcc 0001.c -o 0001 && ./0001
```

- If compiling succeeds, `./0001` runs.
- If compiling fails, it stops there.

That protects you from accidentally running an old program after a failed compile.

> This `&&` belongs to the terminal. Inside C code, `&&` means `and` from Python, and a single `&`, as in `&age`, means "address of".

## Why size 4?

A byte is 8 bits. On your system, GCC gives an `int` 4 bytes (32 bits). C only guarantees at least 16 bits, so we use `sizeof` to ask instead of assuming.

## Why that address?

Memory is numbered byte by byte, and `age` occupies 4 bytes in a row. `%p` shows the number of the first one:

```text
address:   A    A+1   A+2   A+3
          [ -------- age = 20 -------- ]
```

- `0x` means it's written in hexadecimal (digits 0–9 and a–f).
- Yours probably starts with `0x7ff...` because `age` is a local variable, so it lives on the **stack**, which sits high up in the program's virtual memory.
- It doesn't mean your laptop has that much RAM. These are **virtual addresses**.
- It will likely change on each run, because the OS shuffles the layout to make attacks harder.

### Why the address changes on each run

This shuffling is called **ASLR** (Address Space Layout Randomization). Each time you start your program, the OS picks a new random starting point for areas of its memory, including the stack. Your variables are placed relative to that starting point, so their addresses move with it.

**Why it helps:** many attacks work by overwriting memory and then sending the program to a particular address. If the addresses are different every run, the attacker has to guess, and a wrong guess usually just crashes the program.

What changes is *where* the box is. Its value and size stay the same.

Try it with three variables:

```c
#include <stdio.h>

int main(void) {
    int age = 20;

    printf("value: %d\n", age);
    printf("size: %zu\n", sizeof age);
    printf("address: %p\n", (void *)&age);

    int height = 170;
    printf("height at: %p\n", (void *)&height);

    int het = 1770;
    printf("height at: %p\n", (void *)&het);

    return 0;
}
```

**Output, first run:**

```text
value: 20
size: 4
address: 0x7ffe55a7f7bc
height at: 0x7ffe55a7f7c0
height at: 0x7ffe55a7f7c4
```

**Output, second run:**

```text
value: 20
size: 4
address: 0x7fff79cec7cc
height at: 0x7fff79cec7d0
height at: 0x7fff79cec7d4
```

All the addresses moved between runs, but within each run they are 4 bytes apart, the size of one `int`. The compiler chose that arrangement, and C doesn't promise it.

---

# Next: Pointers

A **pointer** is a variable that holds an address.

```c
#include <stdio.h>

int main(void) {
    int age = 20;
    int *p = &age;      // p holds age's address

    *p = 25;            // go there and change it

    printf("age = %d\n", age);
    printf("p   = %p\n", (void *)p);
    printf("*p  = %d\n", *p);
    return 0;
}
```

**Output:**

```text
age = 25
p   = 0x7fff9c5a547c
*p  = 25
```

| Code | Read it as |
|---|---|
| `int *p` | `p` is a pointer to an `int` |
| `&age` | address of `age` |
| `*p` | the value at the address in `p` |

`int main(void)` reads in three parts:

| Part | Meaning |
|---|---|
| `int` | the function returns an `int` (your `return 0`) |
| `main` | its name; a C program starts here |
| `(void)` | it takes no inputs |

`(void *)` is needed only when printing an address with `%p`.

## Swapping program

```c
#include <stdio.h>

int main(void) {
    int a = 677;
    int *p = &a;
    int b = 10;
    int *q = &b;

    int x = *p;
    *p = *q;
    *q = x;

    printf("a: %d\n", a);
    printf("addr a: %p\n", (void *)p);

    printf("b: %d\n", b);
    printf("addr b: %p\n", (void *)q);

    return 0;
}
```

**Output:**

```text
a: 10
addr a: 0x7fffcd7f7eec
b: 677
addr b: 0x7fffcd7f7ef0
```

---

## Why do pointers matter?

You could have swapped `a` and `b` without them. They become essential when **another function** needs to change your variables.

Predict what this prints before running it, as `0003.c`:

```c
#include <stdio.h>

void change(int n) {    // `void` before `change` means it returns nothing.

    n = 100;
}

int main(void) {
    int a = 5;
    change(a);
    printf("a: %d\n", a);
    return 0;
}
```

`n` is changed from 5 to 100. `a` is unchanged.

#### Doubt: How does calling a function exactly works?

```c
change(a);    // really means: int n = a;  then run the function
```

Yes, `n` existed separately. `change(a)` doesn't put `n` where `a` is. It creates a new box called `n` and copies `a`'s value into it. C always passes arguments this way.


## To change `a`:

```c
#include <stdio.h>

void change(int *n) {
    *n = 100;
}

int main(void) {
    int a = 5;
    change(&a);
    printf("a: %d\n", a);
    return 0;
}
```

**Output:**

```text
a: 100
```

---

# Exercise: `0004.c`

1. Make a function called `swap`, above `main`. It takes two addresses and exchanges the values stored there.
2. In `main`, create `a = 5` and `b = 10`.
3. Print `a` and `b`.
4. Call `swap`, giving it the addresses of `a` and `b`.
5. Print them again.

```c
#include <stdio.h>

void swap(int *p, int *q) {
    int x = *p;
    *p = *q;
    *q = x;
}

int main(void) {
    int a = 484;
    int b = 576;
    swap(&a, &b);
    printf("a: %d\n", a);
    printf("b: %d\n", b);

    return 0;
}
```

**Output:**

```text
a: 576
b: 484
```

---

# Two pointers, one box

```c
int a = 5;
int *p = &a;
int *q = p;
*q = 8;
printf("%d %d\n", a, *p);
```

What does it print, and why? Answer without running it.

**Output:**

```text
8 8
```

```text
  p  ──┐
       ├──►  a: [ 8 ]
  q  ──┘
```

---
