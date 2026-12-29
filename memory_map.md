# Three types of data storage

| Address | Memory area | What goes there |
|---|---|---|
| Lower ⬇ | Code | functions |
| | Static memory | global variables etc. |
| | Free store (**heap**) | data allocated and freed with `malloc` / `free` |
| | *free space* | ⬆ the stack grows in this direction |
| Higher | Automatic memory (**stack**) | automatic (local) variables |

*The location of each memory area may differ depending on the compiler implementation.*

---

# Memory map in a C program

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

# Stack and stack frame

The stack is used for storing local variables (and return addresses).
