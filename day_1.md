# C, Day 1: Memory Basics and Pointers


| Command | Meaning |
|---|---|
| `ls` | list files |
| `cd folder` | go into a folder |
| `cd ~` | go home |
| `mkdir -p name` | make a folder (the name is my choice, case-sensitive) |
| `mv file folder/` | move a file |
| `nano file.c` | edit a file (Ctrl+O, Enter saves; Ctrl+X exits) |
| `code .` | open the current folder in VS Code |

## 5. Compiling and running

```bash
gcc -g -Wall -Wextra 0001.c -o 0001 && ./0001
```

| Part | Meaning |
|---|---|
| `gcc` | run the compiler |
| `-g` | keep debugging information |
| `-Wall -Wextra` | turn on warnings |
| `0001.c` | input file |
| `-o 0001` | name of the program to create |
| `&&` | run the next command only if this one succeeded |
| `./0001` | run `0001` from this folder |

An **error** stops the build. A **warning** means it compiled but something looks wrong.

The output appears in the terminal (in VS Code, Ctrl+`).

## 1. Lesson code

### Where things live in memory (`memo.c`)

```c
#include <stdio.h>
#include <stdlib.h>

int g = 42;

int main(void) {
    int x = 7;
    int *p = malloc(sizeof *p);

    printf("code:  %p\n", (void *)main);
    printf("data:  %p\n", (void *)&g);
    printf("heap:  %p\n", (void *)p);
    printf("stack: %p\n", (void *)&x);

    free(p);
    return 0;
}
```

My output:

```text
code:  0x566c898a81a9
data:  0x566c898ab010
heap:  0x566c92793010
stack: 0x7fff3032d13c
```

Code and data sit close together, the heap is above them, and the stack is far higher. These are **virtual addresses**. Printing a function's address with `(void *)` works on this system but is not guaranteed by the C standard.

### A variable is a box (`0001.c`)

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

### Pointers: swapping inside `main` (`0002.c`)

```c
#include <stdio.h>

int main(void) {
    int a = 677;
    int *p = &a;
    int b = 10;
    int *q = &b;

    int x = *p;   // save a
    *p = *q;      // a gets b
    *q = x;       // b gets the saved value

    printf("a: %d\n", a);
    printf("addr a: %p\n", (void *)p);
    printf("b: %d\n", b);
    printf("addr b: %p\n", (void *)q);

    return 0;
}
```

### A function changing my variable (`0003.c`)

This does **not** change `a`, because `n` is a copy:

```c
void change(int n) {
    n = 100;
}
// change(a);   a is still 5
```

This does:

```c
#include <stdio.h>

void change(int *n) {
    *n = 100;
}

int main(void) {
    int a = 5;
    change(&a);
    printf("a: %d\n", a);   // 100
    return 0;
}
```

### Swap as a function (`0004.c`)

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
    printf("a: %d\n", a);   // 576
    printf("b: %d\n", b);   // 484

    return 0;
}
```

## 7. C doubts, solved

**What are `%d`, `%zu`, `%p`?** Blanks in `printf`, filled by the values after the comma: `int`, size, address. `\n` is a new line.

**What does `(void *)&age` do?** `&age` gives the address. `(void *)` only changes its type to what `%p` expects. The cast is needed for printing, not every time I use an address.

**Why `int main(void)`?** `main` returns an `int`, takes no inputs, and is where the program starts.

**What is `return 0`?** A report to whoever ran the program: 0 means success, anything else means failure. I choose the number. `echo $?` shows the last command's result.

**Why did output still appear with `return 1`?** The `printf` lines run before `return`.

**Why is `int` 4 bytes?** It is on this machine. The target machine decides, so use `sizeof`. For exact sizes use `int32_t` and `int64_t` from `<stdint.h>`.

**Why such a big address?** Memory is numbered byte by byte, shown in hexadecimal. Local variables are on the stack, high in virtual memory. My two neighbouring `int`s were 4 bytes apart, though C does not promise that.

**Does `malloc` move a variable to the heap?** No. It creates a new, separate block and returns its address. It lasts until `free`. Forgetting `free` causes a memory leak. Globals and `static` variables live in the data/BSS area.

**Why didn't `change(a)` change `a`?** C passes a **copy** of each argument. To change the original, pass its address.

## 8. Recap

| Code | Meaning |
|---|---|
| `int *p = &a;` | `p` is a pointer holding `a`'s address |
| `&a` | the address of `a` |
| `*p` | the value at the address stored in `p` |
| `*p = 8;` | write 8 there |
| `int *q = p;` | `q` points to the same thing as `p` |

**Next, Day 2:** `if`, loops, input and first arrays. Warm-up: rewrite `swap` from a blank file.
