# C, Day 1: Setup, Memory Basics and Pointers

*28–29 December 2026. Background: Python only.*

## Contents

1. [The big picture](#1-the-big-picture)
2. [Setup on Windows](#2-setup-on-windows)
3. [Problems I hit and how they were solved](#3-problems-i-hit-and-how-they-were-solved)
4. [Concepts I asked about](#4-concepts-i-asked-about)
5. [Compiling and running](#5-compiling-and-running)
6. [Lesson code](#6-lesson-code)
7. [C doubts, solved](#7-c-doubts-solved)
8. [Recap](#8-recap)

---

## 1. The big picture

| Piece | What it is | Job |
|---|---|---|
| Windows | Host operating system | Runs everything |
| WSL | Windows Subsystem for Linux | Lets Linux run inside Windows |
| Ubuntu | A Linux distribution | The Linux system I installed |
| GCC | Compiler | Turns C code into a program |
| GDB | Debugger | Pauses a program to inspect it |
| Valgrind | Memory checker | Finds memory mistakes |
| VS Code | Editor | Where I write code |

## 2. Setup on Windows

In **Command Prompt run as administrator**:

```bat
dism /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

Restart, then check that both say `Enabled`:

```bat
dism /online /get-features /format:table | findstr /i "Subsystem VirtualMachine"
```

Install Ubuntu:

```bat
wsl --install -d Ubuntu --web-download
```

In Ubuntu, install the tools:

```bash
sudo apt update
sudo apt install build-essential gdb valgrind
gcc --version
```

For VS Code:

1. Install VS Code on Windows.
2. Install the **WSL** extension.
3. In Ubuntu, run `mkdir -p ~/c`, `cd ~/c`, then `code .`
4. In the window that says **WSL: Ubuntu**, install the **C/C++** extension.

## 3. Problems I hit and how they were solved

| Problem | Cause | Fix |
|---|---|---|
| Ubuntu showed only as a web search | Not installed yet | `wsl --install -d Ubuntu` |
| "Reboot required" again and again | The WSL feature was `Disabled`; a Windows update was probably pending too | Update, enable both features, restart |
| `dism ... findstr` printed nothing | Missing space in `"Subsystem VirtualMachine"` | Add the space |
| `Unable to locate package build-essentital` | Typo | `build-essential` |
| `cd: too many arguments` | Two commands typed on one line | Press Enter after each |
| `goomar56.c: command not found` | Typed only a file name | `nano goomar56.c` |
| `lesson1.c: No such file or directory` | Terminal was in the wrong folder | `cd ~/c/day_1` |
| Only one line of output | File not saved | Ctrl+S, then compile again |
| `input file is the same as output file` | Missing `&&` | `-o 0001 && ./0001` |

**Debugging method:** read the exact message, stop repeating a fix that changes nothing, list what the thing depends on, and check each one. Change one thing at a time.

## 4. Concepts I asked about

- **Kernel:** the core of an operating system. It manages the CPU, memory and devices. Linux is a kernel.
- **Distribution:** a complete OS built around the Linux kernel. Ubuntu is built on Debian.
- **Virtual machine:** a computer made of software, running its own OS. The real computer's OS is the *host*, the one inside is the *guest*. (The Java and Python "virtual machines" are different: they only run programs.)
- **Extension (plugin):** an add-on that gives an app extra features. **WSL** connects VS Code to Ubuntu. **C/C++** adds suggestions, error underlines and debug buttons. C can be written without it.
- **`sudo apt install`:** `sudo` runs as administrator, `apt` installs software.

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

## 6. Lesson code

### Where things live in memory (`goomar56.c`)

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
