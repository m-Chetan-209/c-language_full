more agruments, less arguments

In a line like this:

c
printf("a = \n", a);   // no %d, but one argument

there's an argument that nothing asks for, so it never gets printed. The program still compiles and runs, which is why it's worth reading warnings.
warning: too many arguments for format [-Wformat-extra-args]

Predict this one before trying it: what happens in the opposite case, with a %d but no argument?

c
printf("a = %d\n");

hen on to if. It works as in Python, but the condition goes in parentheses, blocks use braces, and elif becomes else if:

c
if (x > 0) {
    printf("positive\n");
} else if (x < 0) {
    printf("negative\n");
} else {
    printf("zero\n");
}

One trap: = assigns, while == compares.

Your turn (0002.c): set int guess and int secret to any values, then print too high, too low or correct. This is the core of your guessing game.

Getting input is done with scanf:

c
int guess;
printf("Enter your guess: ");
scanf("%d", &guess);

Add this to main and pass guess to your function. Think about yesterday's swap: why does guess need & here?
scanf has to write into guess, so it needs the address. printf only needs to read the value, so a copy is enough. It's the same reason as swap

#include <stdio.h>

int john(int secret, int guess){
    if (secret == guess) {
        printf("correct guess!\n");
    } else if (secret < guess){
        printf("too large\n");
    } else{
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

A while loop looks like this:

c
int i = 0;
while (i < 3) {
    printf("%d\n", i);
    i++;          // same as i += 1
}

Your turn: make the game keep asking until the player guesses 56. Think about two things:

What condition keeps the loop going? (!= means "not equal")
Which lines need to be inside the loop?
claude small code for this? ....... the part quarater part i did here.......

And yes, they are two different variables. guess in main is local to main. The guess in john is a parameter, local to john, and starts out as a copy of whatever you pass in. The matching names mean nothing to C.

You can check this yourself. Add this line in both main and john:

c
printf("%p\n", (void *)&guess);

claude the code of the bug: ......
Great bug to hit, and the compiler warned you about it: scanf wanted an int * (the address of an int), but you gave it an int ** (the address of a pointer).

c
int guess;
int *p = &guess;   // p ALREADY holds guess's address
scanf("%d", &p);   // &p is the address of p itself

So follow the 57:

scanf writes 57 into p, not into guess.
p no longer holds guess's address. It's partly overwritten with 57 and points somewhere meaningless.
*p tries to read from that place.
The operating system stops your program: segmentation fault, meaning you touched memory you aren't allowed to.

ariables declared inside a while are also local variables, on the stack. The difference is their scope: they exist only inside those braces.

claude code for int overflow......
You've found integer overflow. An int on your system is 4 bytes, so it only holds about -2.1 billion to +2.1 billion (2,147,483,647 is the maximum).

234132421343 doesn't fit. Strictly, scanf gives undefined behavior here, but on your setup it typically keeps only the lowest 4 bytes, which read as a negative number. That's why a huge guess says too small.

Check it yourself. Add this right after scanf:

c
printf("you entered: %d\n", guess);

Enter 234132421343 again. I expect -2090779937.

In Python you never see this, because its integers grow as needed. C's have a fixed size.

hen try the other experiment: type abc. Predict first, and be ready with Ctrl+C.
claude the faulty code with the output here............


you made an infinite loop. Press Ctrl+C to stop it. (Also, -2090779937 is exactly the overflow value from before.)

From the output, it looks like you typed something that isn't a number. Here's why that loops:

scanf("%d", ...) sees a letter, which can't be an int, so it gives up.
It leaves guess unchanged (still the old value).
It leaves the letters waiting in the input.
The loop comes around, scanf sees the same letters, and fails again. Forever.

The fix: scanf returns how many values it successfully read, so here 1 means success and 0 means the input wasn't a number. You can capture it:

c
int result = scanf("%d", &guess);

To throw away the bad input, up to the end of the line:

c
int c;
while ((c = getchar()) != '\n' && c != EOF);

Your turn: inside the loop, if result isn't 1, print numbers only, clear the input, and don't call john. Otherwise carry on as before.



#include <stdio.h>

int john(int secret, int guess){
    if (secret == guess) {
        printf("correct guess!\n");
    } else if (secret < guess){
        printf("too large\n");
    } else{
        printf("too small\n");
    }
    return 0;
}

int main(void){
    int guess = 0;
    while (guess != 57) {
    
        printf("entr your guess: ");
        int result= scanf("%d", &guess);
        if (result != 1){
            int c;
            while ((c = getchar()) != '\n' && c != EOF);
            printf("numbers only\n");
        } 
        else{
            john(57, guess);
        }
    }
    return 0;
}






Next: the for loop. It puts the start, condition and step on one line:

c
for (int i = 0; i < 3; i++) {
    printf("%d\n", i);
}

It's like Python's for i in range(3).

Your turn (new file, 0004.c): give the player only 5 attempts. Copy your game there and use a for loop instead of the while.

Stop early on a correct guess: break; exits a loop, as in Python.
After the loop, print out of attempts only if they never got it.

claude my faulty attempt to capture what func returned here..........
o use what a function returns, save it:

c
int r = john(57, guess);

But there's a second catch: look at your john. It returns 0 in every case, so it can't tell you whether the guess was right.

Your fix (press Ctrl+C first):

Make john return 1 when the guess is correct and 0 otherwise.
In main, save the result and break if it's 1.


hey claude faulty code here...........
You're using one variable for two different questions:

Was it a number? That's what scanf returns.
Was the guess right? That's what check returns.

Your if (r != 1) is testing check's answer, so "numbers only" depends on whether the guess was right. And check has already run, printing too small, before you test anything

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
    int won=0;
    for (int i = 0; i < 5; i++) {
        printf("Enter your guess: ");
        int result = scanf("%d", &guess);
        if (result != 1){
            int c;
            while ((c = getchar()) != '\n' && c != EOF);
            printf("numbers only\n");
            i--;
            continue;
        }
        int r = check(57, guess);
        if (r == 1){
            won =1;
            break;
        }
    } 
    if (won ==0){
        printf("out of attempts!!\n");
    } 
    return 0;
}


Last topic for Day 2: arrays. An array is a fixed number of values of one type, side by side in memory:

c
int a[5] = {10, 20, 30, 40, 50};
printf("%d\n", a[0]);   // 10, indexing starts at 0 as in Python

Unlike a Python list, it can't grow, and C doesn't check whether your index is in range.

Your turn (0004.c): make int guesses[5];, store five numbers typed by the user using a for loop, then print them all with a second loop.

Predict before trying: what will guesses[10] print? claude here.........


```c
int main(void){
    int a[5] = {};
    for (int i =0; i<5; i++){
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

???
&a[i] is exactly right. Each number now goes into its own slot.

One thing changed, though: i-- is gone. Type abc on the second number and the loop still moves on, leaving a[1] as 0. Put it back in the bad-input branch, with the end-of-input check above it:

c
if (res == EOF) break;

Also add the \n to Numbers only!!.

Then write the second loop, after the first one closes, to print all five. Test with 1, abc, 2, 3, 4, 5. You should get back 1 2 3 4 5.


hey claude faulty coide here...............
he error: printf's first argument must be a format string, and you gave it a number. Use the pattern you used for guess: "%d\n" first, then the value.

The loop line on 14 has two more bugs:

int i; has no starting value.
i>5 is false at the start for any sensible i. Compare it with your first loop.

Fix all three yourself. The i-- is also still missing from the input loop.

1. The while line

c
while ((c = getchar()) != '\n' && c != EOF);
getchar() reads one character from the input.
c = ... stores it in c.
!= '\n' means keep going until you reach the Enter.
&& c != EOF also stops if the input has ended.
; means the loop body is empty, since reading is the work.

So for abc⏎ it reads and throws away a, b, c, then stops at the Enter.

2. Why a can live outside a function

Declarations are allowed outside functions. Actions (loops, if, calling printf on its own line) must be inside one.

a is now a global: every function can see it, it starts as all zeros, and it lasts for the whole program. It isn't on the stack. We'll map out where it lives on Day 6.

3. No lists?

C has no built-in list. Arrays are fixed in size and don't track how many items you've used. For something that grows, you manage the memory yourself, which you'll learn on Day 7, and on Day 8 you'll build your own list.



Why it matters: without this line, Ctrl+D would give res != 1, so you'd print Numbers only!!, do i--, and try again. There's nothing left to read, so that could repeat forever.

It must come before the if (res != 1) block, because EOF is also "not 1".

Try it: run the program, press Ctrl+D at the first prompt, and it should stop asking. It will then print five zeros, since nothing was stored.

res isn't the number you typed. It's how many numbers scanf managed to read. The number itself goes into a[i].

c
int res = scanf("%d", &a[i]);
//  ^ how many it got      ^ where the value goes
You type	res	a[i]	res != 1
37	1	37	false, accepted
1	1	1	false, accepted
999	1	999	false, accepted
abcf	0	unchanged	true, "numbers only"


# include <stdio.h>

int a[5] = {};
int main(void){
    for (int i =0; i<5; i++){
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
    for (int i=0; i<5; i++){
        printf("%d\n", a[i]);
    }
}
