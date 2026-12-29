# C/C++ Setup Notes

## 1. Why Linux, not Windows?

| | Choice | Notes |
|---|---|---|
| **Linux** | ✅ | Open source, with good tools for studying memory |
| **Windows** | ❌ | Closed source, and Valgrind doesn't run on it natively |

- **Linux** is technically the **kernel**: the core program of an OS, which manages programs and hardware.
- **Ubuntu** is an OS, also called a **Linux distribution**. It is based on Debian.

```mermaid
flowchart LR
    A[Linux kernel] --> B[Debian] --> C[Ubuntu]
```

## 2. Install the tools

```bash
sudo apt update
sudo apt install gcc gdb valgrind
```

| Tool | Purpose |
|---|---|
| `gcc` | Compiler: turns code into a program |
| `gdb` | Debugger: inspects a running program |
| `valgrind` | Finds memory mistakes |

## 3. Write code with nano

```bash
mkdir ~/c        # create a directory named "c"
cd ~/c           # go into it
nano file1.c     # open the editor
```

Save with `Ctrl+O` then `Enter`, and exit with `Ctrl+X`.

Compile and run, all inside Ubuntu:

```bash
gcc file1.c -o file1
./file1
```

## 4. Write code with VS Code (graphical editor)

VS Code takes the place of `nano`. Install these extensions:

- **WSL**: connects VS Code to Ubuntu
- **C/C++**: makes writing C/C++ cleaner and easier

Then, in the Ubuntu terminal:

```bash
cd ~/c
code .           # "." means the folder I'm in right now
```

VS Code opens connected to Ubuntu, so it can use `gcc`, `gdb` and `valgrind`.

## 5. Virtualisation

- **Virtualisation** is the processor's hardware support for virtual machines (VMs). It is enabled in the **BIOS**.
- A **VM** runs its own OS.

Examples:

- WSL 2 running Ubuntu
- AWS EC2
- Android Emulator

## 6. Debugging
**Debugging** is finding out why a program does something different from what you expected, then fixing it. 
The finding is usually the hard part, and it's less about guessing and more about checking.

1. Reproduce it: find an input that makes it go wrong every time.
2. Predict what each value should be.
3. Look at what it actually is, using printf or GDB.
4. Narrow down to the first line where the two differ.
5. Fix that cause, then run it again.

## 7. Other commands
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
