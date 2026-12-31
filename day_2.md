# C Day 2: `if`, loops, `scanf` and arrays

## Contents

1. [More and fewer arguments in `printf`](#1-more-and-fewer-arguments-in-printf)
2. [`if`](#2-if)
3. [Input with `scanf`](#3-input-with-scanf)
4. [`while`](#4-while)
5. [Local variables](#5-local-variables)
6. [Bug: segmentation fault](#6-bug-segmentation-fault)
7. [Integer overflow](#7-integer-overflow)
8. [Bug: infinite loop on letters](#8-bug-infinite-loop-on-letters)
9. [`for` and `break`](#9-for-and-break)
10. [Arrays](#10-arrays)

---

## 1. More and fewer arguments in `printf`

```c
printf("a = \n", a);   // no %d, but one argument
```

There is an argument that nothing asks for, so it never gets printed. The program still compiles and runs, which is why warnings are worth reading:

```text
warning: too many arguments for format [-Wformat-extra-args]
```

**Predict:** what happens in the opposite case, with a `%d` but no argument?

```c
printf("a = %d\n");
```

## 2. `if`

It works as in Python, but the condition goes in parentheses, blocks use braces, and `elif` becomes `else if`.

```c
if (x > 0) {
    printf("positive\n");
} else if (x < 0) {
    printf("negative\n");
} else {
    printf("zero\n");
}
```

One trap: `=` assigns, while `==` compares.

**Exercise:** set `int guess` and `int secret` to any values, then print `too high`, `too low` or `correct`. This is the core of the guessing game.

## 3. Input with `scanf`

```c
int guess;
printf("Enter your guess: ");
scanf("%d", &guess);
```

`scanf` has to **write** into `guess`, so it needs the address. `printf` only needs to **read** the value, so a copy is enough. It is the same reason as in `swap`.

```c
#include <stdio.h>

int john(int secret, int guess){
    if (secret == guess) {
        printf("correct guess!\n");
    } else if (secret < guess){
        printf("too large\n");
    } else {
        printf("too small\n");
    }
    return 0;
}

int main(void){
    int guess;
    printf("enter your guess: ");
    scanf("%d", &guess);
    john(77, guess);
    return 0;
}
```

## 4. `while`

```c
int i = 0;
while (i < 3) {
    printf("%d\n", i);
    i++;          // same as i += 1
}
```

**Exercise:** make the game keep asking until the player guesses 57. Think about two things:

- What condition keeps the loop going? (`!=` means "not equal")
- Which lines need to be inside the loop?

**Solution** (uses `john` from above):

```c
int main(void){
    int guess = 0;
    while (guess != 57) {
        printf("entr your guess: ");
        scanf("%d", &guess);
        john(57, guess);
    }
    return 0;
}
```

## 5. Local variables

`guess` in `main` and `guess` in `john` are two different variables. The one in `john` is a parameter, local to `john`, and starts out as a copy of what you pass in. The matching names mean nothing to C.

Check it by adding this line in both functions:

```c
printf("%p\n", (void *)&guess);
```

Variables declared inside a `while` are also local variables, on the stack. The difference is their **scope**: they exist only inside those braces.

## 6. Bug: segmentation fault

**Faulty code:**

```c
int main(void){
    int guess;
    int *p = &guess;
    printf("entr your guess: ");
    scanf("%d", &p);        // bug
    john(57, *p);
}
```

**Output:**

```text
   19 |     scanf("%d", &p);
      |            ~^   ~~
      |             |   |
      |             |   int **
      |             int *
entr your guess: 57
Segmentation fault         ./0002
```

`scanf` wanted an `int *` (the address of an int), but got an `int **` (the address of a pointer). `p` **already** holds the address of `guess`, while `&p` is the address of `p` itself.

1. `scanf` writes 57 into `p`, not into `guess`.
2. `p` no longer holds the address of `guess`. It is partly overwritten and points somewhere meaningless.
3. `*p` tries to read from that place.
4. The operating system stops the program: you touched memory you aren't allowed to.

**Fix:** `scanf("%d", p);` or `scanf("%d", &guess);`

## 7. Integer overflow

An `int` here is 4 bytes, so it only holds about -2.1 billion to +2.1 billion (the maximum is 2,147,483,647).

```c
int main(void){
    int guess = 0;
    while (guess != 57) {
        printf("entr your guess: ");
        scanf("%d", &guess);
        john(57, guess);
        printf("your num:%d\n", guess);
    }
    return 0;
}
```

```text
entr your guess: 234132421343
too small
your num:-2090779937
```

`234132421343` doesn't fit. Strictly, `scanf` gives **undefined behavior** here, but on this setup it kept only the lowest 4 bytes, which read as a negative number. That is why a huge guess says `too small`. Python integers grow as needed; C integers have a fixed size.

## 8. Bug: infinite loop on letters

Typing a non-number into the code from section 7 gives this, until you press `Ctrl+C`:

```text
your num:-2090779937
entr your guess: too small
your num:-2090779937
entr your guess: too small
your num:-2090779937
entr your guess: too small
...
```

1. `scanf("%d", ...)` sees a letter, which can't be an `int`, so it gives up.
2. It leaves `guess` unchanged.
3. It leaves the letters waiting in the input.
4. The loop comes around and `scanf` fails on the same letters again, forever.

**Fix:** `scanf` returns how many values it successfully read. Here `1` means success and `0` means the input wasn't a number.

```c
int result = scanf("%d", &guess);
```

To throw away the bad input up to the end of the line:

```c
int c;
while ((c = getchar()) != '\n' && c != EOF);
```

**Fixed program:**

```c
#include <stdio.h>

int john(int secret, int guess){
    if (secret == guess) {
        printf("correct guess!\n");
    } else if (secret < guess){
        printf("too large\n");
    } else {
        printf("too small\n");
    }
    return 0;
}

int main(void){
    int guess = 0;
    while (guess != 57) {
        printf("entr your guess: ");
        int result = scanf("%d", &guess);
        if (result == EOF) break;
        if (result != 1){
            int c;
            while ((c = getchar()) != '\n' && c != EOF);
            printf("numbers only\n");
        } else {
            john(57, guess);
        }
    }
    return 0;
}
```

## 9. `for` and `break`

The start, condition and step go on one line. This is like Python's `for i in range(3)`.

```c
for (int i = 0; i < 3; i++) {
    printf("%d\n", i);
}
```

**Exercise:** give the player only 5 attempts.

- Stop early on a correct guess. `break;` exits a loop, as in Python.
- After the loop, print `out of attempts` only if they never got it.

### Faulty attempt: capturing what the function returned

```c
for (int i = 0; i < 5; i++) {
    printf("entr your guess: ");
    scanf("%d", &guess);
    john(57, guess);
    if (john == 0){         // bug
        break;
    }
}
```

```text
0003.c:20:18: warning: the comparison will always evaluate as 'false' for the address of 'john' will never be NULL [-Waddress]
```

`john` without parentheses is the function's **address**, not the result of the call. To use what a function returns, save it:

```c
int r = john(57, guess);
```

`john` also returned `0` in every case, so it couldn't say whether the guess was right. It needs to return `1` when correct and `0` otherwise.

### Faulty attempt: one variable for two questions

`check` is the renamed `john`.

```c
scanf("%d", &guess);
int r = check(57, guess);
if (r != 1){                // bug
    int c;
    while ((c = getchar()) != '\n' && c != EOF);
    printf("numbers only\n");
}
if (r == 1){
    break;
}
```

```text
Enter your guess: t
too small
numbers only
```

There are two different questions:

- **Was it a number?** That is what `scanf` returns.
- **Was the guess right?** That is what `check` returns.

`if (r != 1)` tests the answer from `check`, and `check` has already run and printed `too small` before anything is tested.

### Working program

```c
#include <stdio.h>

int check(int secret, int guess){
    if (secret == guess) {
        printf("correct guess!\n");
        return 1;
    } else if (secret < guess){
        printf("too large\n");
    } else {
        printf("too small\n");
    }
    return 0;
}

int main(void){
    int guess = 0;
    int won = 0;
    for (int i = 0; i < 5; i++) {
        printf("Enter your guess: ");
        int result = scanf("%d", &guess);
        if (result == EOF) break;
        if (result != 1){
            int c;
            while ((c = getchar()) != '\n' && c != EOF);
            printf("numbers only\n");
            i--;
            continue;
        }
        int r = check(57, guess);
        if (r == 1){
            won = 1;
            break;
        }
    }
    if (won == 0){
        printf("out of attempts!!\n");
    }
    return 0;
}
```

## 10. Arrays

An array is a fixed number of values of one type, side by side in memory.

```c
int a[5] = {10, 20, 30, 40, 50};
printf("%d\n", a[0]);   // 10, indexing starts at 0 as in Python
```

Unlike a Python list, it can't grow, and C doesn't check whether your index is in range.

**Exercise:** make `int guesses[5];`, store five numbers typed by the user using a `for` loop, then print them all with a second loop.

**Predict:** what will `guesses[10]` print? It is past the end of the array, so this is **undefined behavior**: there is no guaranteed result.

### First attempt

```c
int a[5] = {};
for (int i = 0; i < 5; i++){
    int res = scanf("%d", &a);      // bug: should be &a[i]
    if (res != 1){
        int c;
        while ((c = getchar()) != '\n' && c != EOF);
        printf("Numbers only!!");
        i--;
    }
}
```

### Second attempt

```c
int main(void){
    int a[5] = {};
    for (int i = 0; i < 5; i++){
        printf("give a num: ");
        int res = scanf("%d", &a[i]);
        if (res != 1){
            int c;
            while ((c = getchar()) != '\n' && c != EOF);
            printf("Numbers only!!");
        }
    }
}
```

`&a[i]` is right: each number goes into its own slot. But `i--` is missing, so typing `abc` moves on and leaves that slot as `0`.

### Faulty print loop

```c
for (int i; i>5; i++){
    printf(a[i], "\n");
}
```

```text
0004.c:15:17: error: passing argument 1 of 'printf' makes pointer from integer without a cast [-Wint-conversion]
```

- The first argument of `printf` must be a format string: `printf("%d\n", a[i]);`
- `int i;` has no starting value.
- `i>5` is false at the start for any sensible `i`. It should be `i<5`.

### The `while` line

```c
while ((c = getchar()) != '\n' && c != EOF);
```

- `getchar()` reads one character from the input.
- `c = ...` stores it in `c`.
- `!= '\n'` keeps going until Enter.
- `&& c != EOF` also stops if the input has ended.
- `;` means the loop body is empty, since reading is the work.

For `abc⏎` it reads and throws away `a`, `b`, `c`, then stops at the Enter.

### Why `a` can live outside a function

Declarations are allowed outside functions. Actions (loops, `if`, calling `printf`) must be inside one. A **global** array can be seen by every function, starts as all zeros, lasts for the whole program and isn't on the stack.

### Does C have lists?

C has no built-in list. Arrays are fixed in size and don't track how many items you've used. For something that grows, you manage the memory yourself.

### End of input (`EOF`)

Without the `EOF` check, `Ctrl+D` gives `res != 1`, so the program prints `Numbers only!!`, does `i--` and tries again. There is nothing left to read, so this repeats forever.

The check must come **before** `if (res != 1)`, because `EOF` is also "not 1". With it, pressing `Ctrl+D` at the first prompt stops the asking, and five zeros are printed.

### What `scanf` returns

`res` isn't the number you typed. It is how many numbers `scanf` managed to read. The number itself goes into `a[i]`.

```c
int res = scanf("%d", &a[i]);
//  ^ how many it got      ^ where the value goes
```

| You type | `res` | `a[i]`    | `res != 1`           |
|----------|-------|-----------|----------------------|
| `37`     | 1     | 37        | false, accepted      |
| `1`      | 1     | 1         | false, accepted      |
| `999`    | 1     | 999       | false, accepted      |
| `abcf`   | 0     | unchanged | true, "numbers only" |

### Final program

```c
#include <stdio.h>

int a[5] = {};

int main(void){
    for (int i = 0; i < 5; i++){
        printf("give a num: ");
        int res = scanf("%d", &a[i]);
        if (res == EOF) break;
        if (res != 1){
            int c;
            while ((c = getchar()) != '\n' && c != EOF);
            printf("Numbers only!!\n");
            i--;
        }
    }
    for (int i = 0; i < 5; i++){
        printf("%d\n", a[i]);
    }
}
```
