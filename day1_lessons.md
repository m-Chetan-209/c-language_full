Lesson 1: a variable is a box in memory

Memory is a long row of numbered bytes. A variable is a box made of some of those bytes. It has a type, a size, a value and an address (where it sits).

Make a new file in your C folder, lesson1.c:

c
#include <stdio.h>

int main(void) {
    int age = 20;

    printf("value: %d\n", age);
    printf("size: %zu\n", sizeof age);
    printf("address: %p\n", (void *)&age);
    return 0;
}

#include <stdio.h>: lets you use printf
int main(void): where the program starts
int age = 20;: a box for a whole number, holding 20
%d, %zu, %p: blanks for a number, a size and an address
&age: "the address of age"
; ends a statement, and { } groups them
