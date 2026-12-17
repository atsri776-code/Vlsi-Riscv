# RISC-V Workshop Labs: Module 1 and Module 2

Hands-on labs that follow C code all the way down to RISC-V machine instructions using the RISC-V GNU toolchain and the **Spike** ISA simulator with the **proxy kernel (pk)**.

| Module | Topic | Result |
|---|---|---|
| **Module 1** | Compile C for RISC-V, disassemble it, run it on Spike, explore 64-bit integer limits | `Sum of numbers from 1 to 5 is 15` |
| **Module 2** (Week 2) | Call a hand-written RISC-V assembly function from C | `Sum of number from 1 to 9 is 45` |

---

## Table of Contents

- [Common Environment](#common-environment)
- [Repository Layout](#repository-layout)
- [Module 1: From C to RISC-V](#module-1-from-c-to-risc-v)
  - [1.1 Objectives](#11-objectives)
  - [1.2 Sum of 1 to N in C](#12-sum-of-1-to-n-in-c)
  - [1.3 Cross-compile for RISC-V](#13-cross-compile-for-risc-v)
  - [1.4 Disassemble the Binary](#14-disassemble-the-binary)
  - [1.5 Run on Spike](#15-run-on-spike)
  - [1.6 Debug and Step Through on Spike](#16-debug-and-step-through-on-spike)
  - [1.7 64-bit Integer Ranges](#17-64-bit-integer-ranges)
  - [1.8 Module 1 Summary](#18-module-1-summary)
- [Module 2 (Week 2): C + RISC-V Assembly](#module-2-week-2-c--risc-v-assembly)
  - [2.1 Objectives](#21-objectives)
  - [2.2 Project Files](#22-project-files)
  - [2.3 Source Code Explained](#23-source-code-explained)
  - [2.4 Loop Trace](#24-loop-trace)
  - [2.5 Build and Run](#25-build-and-run)
  - [2.6 Disassembly Analysis](#26-disassembly-analysis)
  - [2.7 Module 2 Summary](#27-module-2-summary)
- [Troubleshooting](#troubleshooting)
- [Key Takeaways](#key-takeaways)

---

## Common Environment

| Item | Details |
|---|---|
| Host | Windows with Oracle VM VirtualBox |
| Guest OS | Ubuntu Linux (VM `vsdworkshop`, user `vsduser@vsdsquadron`) |
| Native compiler | `gcc` |
| RISC-V compiler | `riscv64-unknown-elf-gcc` |
| Disassembler | `riscv64-unknown-elf-objdump` |
| Simulator | `spike` |
| Proxy kernel | `pk` (built in `~/riscv_toolchain/riscv-pk/build`) |
| Editor | Leafpad |

Target configuration used in both modules:

| Flag | Meaning |
|---|---|
| `-march=rv64i` | 64-bit base integer ISA only (no M/A/F/D/C extensions) |
| `-mabi=lp64` | `long` and pointers are 64-bit, `int` is 32-bit |
| `-O1` (Module 1) / `-Ofast` (Module 2) | Optimisation level |

## Repository Layout

```
.
├── README.md
├── module1/
│   ├── sum1ton.c
│   ├── unsignedHighest.c
│   ├── signedHighest.c
│   └── images/            # Module 1 screenshots
└── module2/
    ├── 1to9_custom.c
    ├── load.S
    └── images/            # Module 2 screenshots (optional)
```

---

# Module 1: From C to RISC-V

## 1.1 Objectives

- Write and compile a C program natively with `gcc` and verify its output.
- Cross-compile the same program for RISC-V with `riscv64-unknown-elf-gcc`.
- Read the disassembly with `riscv64-unknown-elf-objdump` and locate `main`.
- Run the RISC-V binary on `spike` through `pk`.
- Use Spike's debug mode to watch registers change instruction by instruction.
- Compare the ranges of signed and unsigned 64-bit integers.

## 1.2 Sum of 1 to N in C

### Source: `sum1ton.c`

```c
#include <stdio.h>

int main() {
    int i, sum = 0, n = 5;
    for (i = 1; i <= n; ++i) {
        sum += i;
    }
    printf("Sum of numbers from 1 to %d is %d", n, sum);
    return 0;
}
```

![sum1ton.c in Leafpad](module1/images/sum1ton_c.png)

### Native build and run

```bash
gcc sum1ton.c
./a.out
```

```
Sum of numbers from 1 to 5 is 15
```

The `printf` has no `\n`, so the shell prompt appears on the same line as the output.

![Native compile and run](module1/images/sum1ton_terminal.png)

Check: 1+2+3+4+5 = 15, which matches n(n+1)/2 = 5·6/2.

## 1.3 Cross-compile for RISC-V

```bash
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c
file sum1ton.o
```

Typical `file` output:

```
ELF 64-bit LSB executable, UCB RISC-V, version 1 (SYSV), statically linked, with debug_info, not stripped
```

Despite the `.o` name, this is a fully linked **executable ELF**, not a relocatable object file.

## 1.4 Disassemble the Binary

```bash
riscv64-unknown-elf-objdump -d sum1ton.o | less
```

In `less`: `/main` then Enter jumps to `main`, `n` goes to the next match, `q` quits.

### Functions in `.text`

| Address | Function | Role |
|---|---|---|
| `0x100b0` | `register_fini` | Registers finalisers via `atexit` |
| `0x100cc` | `_start` | Entry point: sets `gp`, clears BSS, calls `main`, then `exit` |
| `0x10110` | `__do_global_dtors_aux` | C runtime destructor helper |
| `0x10184` | **`main`** | Our program |
| `0x101b0` | `atexit` | Registers exit handlers |
| `0x101c4` | `exit` | Runs handlers and terminates |
| `0x10408` | `printf` | C library output |
| `0x21138` | `__clzdi2` | libgcc helper (count leading zeros) |

![Start of disassembly](module1/images/disassemblysectionofsum1ton.png)

### `main` at `0x10184`

![main section](module1/images/mainsecaddressofsum.png)

```
0000000000010184 <main>:
   10184:  ff010113   addi  sp,sp,-16
   10188:  00113423   sd    ra,8(sp)
   1018c:  00f00613   li    a2,15
   10190:  00500593   li    a1,5
   10194:  00021537   lui   a0,0x21
   10198:  18050513   addi  a0,a0,384        # 21180
   1019c:  26c000ef   jal   ra,10408 <printf>
   101a0:  00000513   li    a0,0
   101a4:  00813083   ld    ra,8(sp)
   101a8:  01010113   addi  sp,sp,16
   101ac:  00008067   ret
```

| Address | Instruction | What it does |
|---|---|---|
| `10184` | `addi sp,sp,-16` | Allocate a 16-byte stack frame |
| `10188` | `sd ra,8(sp)` | Save the return address |
| `1018c` | `li a2,15` | 3rd `printf` argument (`sum` = 15) |
| `10190` | `li a1,5` | 2nd `printf` argument (`n` = 5) |
| `10194` | `lui a0,0x21` | Upper bits of the format string address |
| `10198` | `addi a0,a0,384` | `a0 = 0x21180`, pointer to the format string |
| `1019c` | `jal ra,10408 <printf>` | Call `printf` |
| `101a0` | `li a0,0` | `main` returns 0 |
| `101a4` | `ld ra,8(sp)` | Restore the return address |
| `101a8` | `addi sp,sp,16` | Free the stack frame |
| `101ac` | `ret` | Return to `_start` |

**Observation:** there is no loop in `main`. At `-O1` the compiler evaluated the loop at compile time and replaced `sum` with the constant 15. Use `-O0` to see the loop in assembly.

The tail of the dump shows libgcc helpers such as `__moddi3` and `__clzdi2`:

![Tail of the disassembly](module1/images/sum1tonassemblycode.png)

## 1.5 Run on Spike

```bash
spike pk sum1ton.o
```

```
bbl loader
Sum of numbers from 1 to 5 is 15
```

`bbl loader` is the proxy kernel's boot message. If `pk` is not on your `PATH`, give its full path, for example `spike ~/riscv_toolchain/riscv64-unknown-elf/bin/pk sum1ton.o`.

## 1.6 Debug and Step Through on Spike

```bash
spike -d pk sum1ton.o
```

| Command at the `:` prompt | Purpose |
|---|---|
| `until pc 0 <addr>` | Run until core 0's PC equals `<addr>` |
| `reg 0 <name>` | Print a register of core 0 (for example `reg 0 a2`) |
| *(Enter)* | Execute one instruction |
| `r <n>` | Run `n` instructions |
| `q` | Quit |

```
: until pc 0 100b0
: until pc 0 10184      # stop at the start of main
```

![Spike until pc](module1/images/spikesimulation.png)

> The correct syntax is `until pc 0 100b0` (digit zero as the core number, no word "to").

Stepping from the start and printing registers shows them being built up:

```
core 0: 0x00000000000100b0 (0x00001637) lui  a2, 0x1      ->  a2 = 0x1000
core 0: 0x00000000000100b4 (0x00021537) lui  a0, 0x21      ->  a0 = 0x21000
core 0: 0x00000000000100b8 (0xff010113) addi sp, sp, -16   ->  sp = 0x7fe9b40
```

![Spike register stepping](module1/images/spikesimulation2ofsum1ton.png)

This session was recorded on a build with `n = 100` (native run printed `5050`), where `main` starts at `0x100b0`. Addresses change between builds, so always read your own disassembly before using `until pc`.

## 1.7 64-bit Integer Ranges

### Unsigned: `unsignedHighest.c`

```c
#include <stdio.h>
#include <math.h>

int main() {
    unsigned long long int max = (unsigned long long int)(pow(2,64) - 1);

    printf("Highest number represented by unsigned long long int is %llu\n", max);

    return 0;
}
```

```bash
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o unsignedHighest.o unsignedHighest.c
spike pk unsignedHighest.o
```

```
Highest number represented by unsigned long long int is 18446744073709551615
```

![Unsigned program](module1/images/unsignedhighestprogram.png)
![Unsigned on Spike](module1/images/unsignedspikesimulation.png)

> **Portability note:** `pow(2,64)` is a `double`; subtracting 1 is lost to rounding and the out-of-range cast is undefined behaviour. It printed correctly here because of compile-time folding. The reliable alternatives are `ULLONG_MAX` or `~0ULL`.

### Signed: `signedHighest.c`

```c
#include <stdio.h>
#include <limits.h>

int main() {
    long long int max = LLONG_MAX;
    long long int min = LLONG_MIN;

    printf("Highest number represented by signed long long int is %lld\n", max);
    printf("Lowest number represented by signed long long int is %lld\n", min);

    return 0;
}
```

```
Highest number represented by signed long long int is 9223372036854775807
Lowest number represented by signed long long int is -9223372036854775808
```

![Signed program](module1/images/signedhighestprogram.png)
![Signed on Spike](module1/images/signedspikesimulation.png)

### Range comparison

| Type (64-bit) | Minimum | Maximum | Formula |
|---|---|---|---|
| `unsigned long long` | 0 | 18,446,744,073,709,551,615 | 0 to 2⁶⁴ − 1 |
| `long long` (signed) | −9,223,372,036,854,775,808 | 9,223,372,036,854,775,807 | −2⁶³ to 2⁶³ − 1 |

Use `%llu` for unsigned and `%lld` for signed.

## 1.8 Module 1 Summary

| Program | Target | Output |
|---|---|---|
| `sum1ton.c` (native `gcc`) | x86 host | `Sum of numbers from 1 to 5 is 15` |
| `sum1ton.c` (Spike) | RV64I, LP64, `-O1` | `Sum of numbers from 1 to 5 is 15` |
| `unsignedHighest.c` | RV64I, LP64, `-O1` | `18446744073709551615` |
| `signedHighest.c` | RV64I, LP64, `-O1` | `9223372036854775807` / `-9223372036854775808` |

---

# Module 2 (Week 2): C + RISC-V Assembly

Module 2 calls a **hand-written RISC-V assembly function** (`load.S`) from a **C program** (`1to9_custom.c`). The program is built with the RISC-V GCC toolchain, run on Spike with `pk`, and then disassembled to see how the compiler translated the C side.

**Result:** `Sum of number from 1 to 9 is 45`

## 2.1 Objectives

- Write a C program that calls a function implemented in assembly.
- Write a RISC-V assembly function that follows the standard calling convention (ABI).
- Compile C and assembly together using `riscv64-unknown-elf-gcc`.
- Run the executable on the Spike simulator.
- Read the disassembly to understand registers, function calls and the stack.

## 2.2 Project Files

| File | Purpose |
|---|---|
| `1to9_custom.c` | C program: `main()` calls `load()` and prints the result |
| `load.S` | RISC-V assembly: implements `load()` (the summing loop) |
| `1to9_custom.o` | Output executable (linked ELF produced by the compiler) |

## 2.3 Source Code Explained

### `1to9_custom.c`

```c
#include <stdio.h>

extern int load(int x, int y);

int main() {
    int result = 0;
    int count = 9;

    result = load(0x0, count+1);

    printf("Sum of number from 1 to %d is %d\n", count, result);
}
```

| Line | Explanation |
|---|---|
| `#include <stdio.h>` | Needed for `printf`. |
| `extern int load(int x, int y);` | Declares `load` as defined in another file (the assembly). The linker connects them. `x` is the start value, `y` the loop limit. |
| `int result = 0;` | Holds the sum. |
| `int count = 9;` | The last number to add. |
| `load(0x0, count+1)` | Calls the assembly function with `x = 0`, `y = 10`. The loop runs while `i < 10`, adding 0, 1, …, 9. |
| `printf(...)` | Prints `count` (9) and `result` (45). |

> Adding 0 does not change the sum, so 0 to 9 gives the same answer as 1 to 9.

### `load.S`

```asm
.section .text
.global load
.type load, @function

load:
    add  a4, a0, zero      # a4 = a0 + 0  -> sum = x (starts at 0)
    add  a2, a1, zero      # a2 = a1 + 0  -> limit = y (10)
    add  a3, a0, zero      # a3 = a0 + 0  -> i = x (0)

loop:
    add  a4, a4, a3        # sum = sum + i
    addi a3, a3, 1         # i = i + 1
    blt  a3, a2, loop      # if (i < limit) goto loop
    add  a0, a4, zero      # a0 = sum (return value)
    ret                    # return to caller
```

**Directives**

| Directive | Meaning |
|---|---|
| `.section .text` | Place the following code in the code section. |
| `.global load` | Make `load` visible to the linker so C can call it. |
| `.type load, @function` | Mark `load` as a function symbol. |

**Registers used (RISC-V ABI)**

| Register | ABI role | Used here as |
|---|---|---|
| `a0` | 1st argument / return value | Input `x` (0); later the returned sum |
| `a1` | 2nd argument | Input `y` (10) |
| `a2` | argument/temporary | Loop limit (10) |
| `a3` | argument/temporary | Loop counter `i` |
| `a4` | argument/temporary | Running sum |
| `zero` (x0) | Hard-wired 0 | Register copy via `add rd, rs, zero` |
| `ra` | Return address | Used by `ret` to jump back to `main` |

**Equivalent C code**

```c
int load(int x, int y) {
    int sum = x;
    int i = x;
    do {
        sum += i;
        i++;
    } while (i < y);
    return sum;
}
```

**Instruction reference**

| Instruction | Type | Description |
|---|---|---|
| `add rd, rs1, rs2` | R-type | `rd = rs1 + rs2` |
| `addi rd, rs1, imm` | I-type | `rd = rs1 + imm` |
| `blt rs1, rs2, label` | B-type | Branch to `label` if `rs1 < rs2` (signed) |
| `ret` | Pseudo | Same as `jalr zero, 0(ra)` |

## 2.4 Loop Trace

Start: `a0 = 0`, `a1 = 10`, so `sum = 0`, `limit = 10`, `i = 0`.

| Iteration | `i` (before) | `sum` after `sum += i` | `i` after `i++` | `i < 10`? |
|:-:|:-:|:-:|:-:|:-:|
| 1 | 0 | 0 | 1 | yes |
| 2 | 1 | 1 | 2 | yes |
| 3 | 2 | 3 | 3 | yes |
| 4 | 3 | 6 | 4 | yes |
| 5 | 4 | 10 | 5 | yes |
| 6 | 5 | 15 | 6 | yes |
| 7 | 6 | 21 | 7 | yes |
| 8 | 7 | 28 | 8 | yes |
| 9 | 8 | 36 | 9 | yes |
| 10 | 9 | **45** | 10 | **no, exit** |

After the loop, `add a0, a4, zero` copies 45 into `a0` and `ret` returns to `main`.

## 2.5 Build and Run

### Compile (C and assembly together)

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o 1to9_custom.o 1to9_custom.c load.S
```

| Option | Meaning |
|---|---|
| `-Ofast` | Highest optimisation level (includes `-O3` and fast-math) |
| `-mabi=lp64` | 64-bit ABI: `long` and pointers 64-bit, `int` 32-bit |
| `-march=rv64i` | Base 64-bit integer ISA only |
| `-o 1to9_custom.o` | Output file name |
| `1to9_custom.c load.S` | GCC compiles the C file, assembles the `.S` file and links both |

> The output is a fully linked executable ELF (`elf64-littleriscv`) despite the `.o` name. `.elf` or `.out` would be more conventional.

### Run on Spike

```bash
spike pk 1to9_custom.o
```

```
bbl loader
Sum of number from 1 to 9 is 45
```

`bbl loader` is the proxy kernel's boot message. The second line is the program's output, and 45 = 1+2+…+9 is correct.

### Reproduce from scratch

```bash
cd ~
cat 1to9_custom.c
cat load.S
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o 1to9_custom.o 1to9_custom.c load.S
spike pk 1to9_custom.o
riscv64-unknown-elf-objdump -d 1to9_custom.o | less
```

## 2.6 Disassembly Analysis

### `main` at `0x100b0`

| Address | Machine code | Instruction | What it does |
|---|---|---|---|
| `100b0` | `ff010113` | `addi sp,sp,-16` | Allocate 16 bytes on the stack |
| `100b4` | `00a00593` | `li a1,10` | `a1 = 10` (compiler already computed `count+1`) |
| `100b8` | `00000513` | `li a0,0` | `a0 = 0` (first argument `x`) |
| `100bc` | `00113423` | `sd ra,8(sp)` | Save the return address |
| `100c0` | `0fc000ef` | `jal ra,101bc <load>` | Call `load` |
| `100c4` | `00050613` | `mv a2,a0` | Move the returned sum into `a2` (3rd `printf` argument) |
| `100c8` | `00021537` | `lui a0,0x21` | Upper bits of the format string address |
| `100cc` | `00900593` | `li a1,9` | `a1 = 9` (`count`) |
| `100d0` | `1a050513` | `addi a0,a0,416` | `a0 = 0x211a0`, address of the format string |
| `100d4` | `360000ef` | `jal ra,10434 <printf>` | Call `printf` |
| `100d8` | `00813083` | `ld ra,8(sp)` | Restore the return address |
| `100dc` | `00000513` | `li a0,0` | `main` returns 0 |
| `100e0` | `01010113` | `addi sp,sp,16` | Free the stack space |
| `100e4` | `00008067` | `ret` | Return from `main` |

### Key observations

1. **Constant folding.** The source says `count+1`, but the disassembly shows `li a1,10`. With `-Ofast`, GCC computed 9 + 1 at compile time.
2. **Calling convention.** `load(0, 10)` receives `a0 = 0`, `a1 = 10`. `printf(fmt, 9, result)` receives `a0 = fmt`, `a1 = 9`, `a2 = result`. Return values come back in `a0`.
3. **Stack frame.** `sp` drops by 16 at entry and is restored at exit. `ra` is saved because `jal` overwrites it on each call.
4. **Address building.** `lui` + `addi` build the 32-bit string address `0x211a0`, since one instruction cannot hold a full 32-bit constant.
5. **`jal` mechanism.** `jal ra, <label>` jumps and stores the return address in `ra`; the callee's `ret` uses it to come back.
6. **Startup code.** `register_fini` (at `0x100e8`) and `_start` (at `0x10104`) come from the C runtime. `_start` sets up `gp`, clears BSS with `memset`, registers exit handlers with `atexit`, then calls `main`.

## 2.7 Module 2 Summary

The assembly function `load` sums the integers 0 to 9 (equivalent to 1 to 9) and returns **45** to the C program. The disassembly confirms the ABI was followed and that the compiler's optimisation produced compact RISC-V code. To sum exactly 1 to 9, call `load(1, 10)`, which also gives 45.

---

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| `spike: command not found` | Add Spike's `bin` directory to `PATH`, or use the full path. |
| `pk` not found | Pass the full path, e.g. `~/riscv_toolchain/riscv-pk/build/pk`. |
| Prompt appears right after program output | The `printf` has no trailing `\n` (Module 1). |
| `Gtk-Message: Failed to load module "canberra-gtk-module"` | Harmless Leafpad warning about a missing sound module. |
| `until pc` does not stop where expected | Addresses change between builds. Re-run `objdump -d` and use the current address. |
| `undefined reference to 'pow'` | Add `-lm` to the compile line. |
| `./sum1ton.o` does not run on the host | A RISC-V ELF cannot run natively on x86. Use `spike pk`. |
| `undefined reference to 'load'` | `load.S` was not included in the compile command (Module 2). |
| Prompt right after `}` or `ret` in `cat` output | The file has no trailing newline. It works, but adding one is good practice. |

## Key Takeaways

- The same C source compiles to different machine code per target; the RISC-V build on Spike matches the native result.
- `objdump -d` links C code to real instructions and shows that `_start` runs before `main`.
- Optimisation (`-O1`, `-Ofast`) can fold constants and even remove loops entirely.
- RISC-V ABI: arguments in `a0`–`a7`, return value in `a0`, return address in `ra`, stack via `sp`.
- A C program can call hand-written assembly using `extern` in C and `.global` in the `.S` file, joined by the linker.
- 64-bit signed values span −2⁶³ to 2⁶³ − 1; unsigned values span 0 to 2⁶⁴ − 1.
- Spike's debug mode (`-d`, `until pc`, `reg`) lets you watch registers change one instruction at a time.