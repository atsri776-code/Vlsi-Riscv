# Module 1: From C to RISC-V: Compile, Disassemble, Simulate

A hands-on lab that takes a simple C program through the complete RISC-V flow: write it, run it natively, cross-compile it for RISC-V (RV64I), inspect the generated assembly, and execute it on the **Spike** ISA simulator with the **pk** (proxy kernel). The module closes with a small exploration of the 64-bit signed and unsigned integer ranges.

---

## Table of Contents

1. [Objectives](#1-objectives)
2. [Environment](#2-environment)
3. [Repository Layout](#3-repository-layout)
4. [Task 1: Sum of 1 to N](#4-task-1-sum-of-1-to-n)
5. [Task 2: Cross-compile for RISC-V](#5-task-2-cross-compile-for-risc-v)
6. [Task 3: Disassemble the Binary](#6-task-3-disassemble-the-binary)
7. [Task 4: Run on Spike](#7-task-4-run-on-spike)
8. [Task 5: Debug and Step Through on Spike](#8-task-5-debug-and-step-through-on-spike)
9. [Task 6: 64-bit Integer Ranges](#9-task-6-64-bit-integer-ranges)
10. [Results Summary](#10-results-summary)
11. [Troubleshooting](#11-troubleshooting)
12. [Key Takeaways](#12-key-takeaways)

---

## 1. Objectives

- Write and compile a C program natively with `gcc` and verify its output.
- Cross-compile the same program for RISC-V using `riscv64-unknown-elf-gcc`.
- Read the disassembly with `riscv64-unknown-elf-objdump` and locate `main`.
- Run the RISC-V binary on `spike` through `pk`.
- Use Spike's interactive debug mode to watch registers change instruction by instruction.
- Compare the ranges of signed and unsigned 64-bit integers on RV64.

## 2. Environment

| Item | Value |
|---|---|
| Host | Windows, running Oracle VM VirtualBox |
| Guest VM | `vsdworkshop` (Ubuntu, GNOME Terminal) |
| User / hostname | `vsduser@vsdsquadron` |
| Native compiler | `gcc` |
| RISC-V compiler | `riscv64-unknown-elf-gcc` |
| Disassembler | `riscv64-unknown-elf-objdump` |
| Simulator | `spike` |
| Proxy kernel | `pk` (in `~/riscv_toolchain/riscv64-unknown-elf/bin/pk`) |
| Editor | Leafpad |

Target configuration used throughout:

| Flag | Meaning |
|---|---|
| `-march=rv64i` | 64-bit base integer ISA only (no M/A/F/D/C extensions) |
| `-mabi=lp64` | `long` and pointers are 64 bits, `int` is 32 bits, no hardware floating-point ABI |
| `-O1` | Basic optimisation level |

## 3. Repository Layout

```
.
├── README.md
├── sum1ton.c
├── unsignedHighest.c
├── signedHighest.c
└── images/
    ├── sum1ton_c.png
    ├── sum1ton_terminal.png
    ├── disassemblysectionofsum1ton.png
    ├── mainsecaddressofsum.png
    ├── sum1tonassemblycode.png
    ├── spikesimulation.png
    ├── spikesimulation2ofsum1ton.png
    ├── unsignedhighestprogram.png
    ├── unsignedspikesimulation.png
    ├── signedhighestprogram.png
    └── signedspikesimulation.png
```

> Copy the screenshots into an `images/` folder so the image links below render on GitHub.

---

## 4. Task 1: Sum of 1 to N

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

The file was written with Leafpad (`leafpad sum1ton.c &`).


### Native build and run

```bash
gcc sum1ton.c
./a.out
```

Output:

```
Sum of numbers from 1 to 5 is 15
```

The `printf` has no trailing `\n`, so the shell prompt appears directly after the output on the same line. Add `\n` to the format string if you want a clean line break.


**Sanity check:** 1 + 2 + 3 + 4 + 5 = 15, which matches `n(n+1)/2 = 5·6/2 = 15`.

---

## 5. Task 2: Cross-compile for RISC-V

```bash
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c
```

Although the output is named `sum1ton.o`, it is a **fully linked ELF executable**, not an intermediate object file. You can confirm this with:

```bash
file sum1ton.o
```

Expected output (as seen for the other programs in this module):

```
ELF 64-bit LSB executable, UCB RISC-V, version 1 (SYSV), statically linked, with debug_info, not stripped
```

> Tip: a name like `sum1ton.elf` avoids confusion with true relocatable `.o` files.

---

## 6. Task 3: Disassemble the Binary

```bash
riscv64-unknown-elf-objdump -d sum1ton.o | less
```

Piping into `less` lets you scroll through the output. Inside `less`, press `/main` and Enter to jump to `main`, `n` for the next match, and `q` to quit.

The dump starts with:

```
sum1ton.o:     file format elf64-littleriscv

Disassembly of section .text:
```

### Functions found in `.text`

| Address | Function | Role |
|---|---|---|
| `0x100b0` | `register_fini` | Registers finalisers via `atexit` |
| `0x100cc` | `_start` | Entry point: sets up `gp`, clears BSS, calls `main`, then `exit` |
| `0x10110` | `__do_global_dtors_aux` | C runtime destructor helper |
| `0x10184` | **`main`** | Our program |
| `0x101b0` | `atexit` | Registers exit handlers |
| `0x101c4` | `exit` | Runs handlers and terminates |
| `0x101f8` | `__libc_fini_array` | Finaliser array runner |
| `0x10408` | `printf` | C library output |
| `0x21138` | `__clzdi2` | libgcc helper (count leading zeros) |


`_start` shows the standard startup sequence: it loads the global pointer with `auipc gp,0x13` and `addi gp,gp,-1732`, zeroes the BSS with `memset`, calls `atexit` and `__libc_init_array`, then calls `main` with `jal ra,10184 <main>` and finally jumps to `exit`.

### Locating `main`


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

`main` is 11 instructions long (44 bytes), spanning `0x10184` to `0x101ac`.

### Instruction-by-instruction walkthrough

| Address | Instruction | What it does |
|---|---|---|
| `10184` | `addi sp,sp,-16` | Allocate a 16-byte stack frame |
| `10188` | `sd ra,8(sp)` | Save the return address on the stack |
| `1018c` | `li a2,15` | 3rd `printf` argument = `sum` = **15** |
| `10190` | `li a1,5` | 2nd `printf` argument = `n` = **5** |
| `10194` | `lui a0,0x21` | Upper bits of the format string address (`0x21000`) |
| `10198` | `addi a0,a0,384` | Add the low part: `a0 = 0x21180`, 1st argument = pointer to the format string |
| `1019c` | `jal ra,10408 <printf>` | Call `printf`, storing the return address in `ra` |
| `101a0` | `li a0,0` | Return value of `main` = 0 |
| `101a4` | `ld ra,8(sp)` | Restore the return address |
| `101a8` | `addi sp,sp,16` | Free the stack frame |
| `101ac` | `ret` | Return to the caller (`_start`) |

### Observation: the loop disappeared

There is no loop and no `add` in `main`. At `-O1`, the compiler evaluated the loop at compile time (`n` is a constant 5) and replaced `sum` with the constant `15`, loaded by `li a2,15`. To see the loop in assembly, compile with `-O0` or make `n` a runtime value (for example, read it from `argv`).

### Calling convention in action

Arguments to `printf(fmt, n, sum)` are passed in `a0`, `a1`, `a2`, following the RISC-V ABI, where `a0` to `a7` carry function arguments and `ra` holds the return address.

### End of the dump

The dump continues through libgcc helpers (`__moddi3`, `__clzdi2`, and so on), ending around address `0x21170`.


---

## 7. Task 4: Run on Spike

```bash
spike pk sum1ton.o
```

Expected output:

```
bbl loader
Sum of numbers from 1 to 5 is 15
```

`bbl loader` is printed by the proxy kernel as it loads the ELF. The line after it is the program's own output, confirming the RISC-V binary produces the same result as the native build.

If `pk` is not on your `PATH`, give its full path:

```bash
spike ~/riscv_toolchain/riscv64-unknown-elf/bin/pk sum1ton.o
```

---

## 8. Task 5: Debug and Step Through on Spike

Spike's `-d` flag starts an interactive debugger.

```bash
spike -d pk sum1ton.o
```

At the `:` prompt, useful commands include:

| Command | Purpose |
|---|---|
| `until pc 0 <addr>` | Run until core 0's program counter equals `<addr>` |
| `reg 0 <name>` | Print register `<name>` of core 0 (for example `reg 0 a2`) |
| *(Enter)* | Execute one instruction |
| `r <n>` | Run `n` instructions |
| `q` | Quit the debugger |

### Running until a chosen address

```bash
spike -d pk sum1ton.o
: until pc 0 100b0

spike -d pk sum1ton.o
: until pc 0 10184      # stop at the start of main
```

Both sessions complete and print `Sum of numbers from 1 to 5 is 15`.


> Note: the first command in the screenshot was typed as `until pc o to 100b0`. The correct syntax is `until pc 0 100b0`, with the digit zero as the core number and no word "to".

### Watching registers change

Stepping through the program from the start with `reg 0 <reg>` after each instruction shows registers being built up:

```
core 0: 0x00000000000100b0 (0x00001637) lui  a2, 0x1
reg 0 a2   ->  0x0000000000001000

core 0: 0x00000000000100b4 (0x00021537) lui  a0, 0x21
reg 0 a0   ->  0x0000000000021000

core 0: 0x00000000000100b8 (0xff010113) addi sp, sp, -16
reg 0 sp   ->  0x000000007fe9b40
```

What this demonstrates:

- `lui a2, 0x1` places `0x1` into the upper 20 bits, so `a2 = 0x1000`.
- `lui a0, 0x21` gives `a0 = 0x21000`, the start of an address that is completed by a following `addi`.
- `addi sp, sp, -16` moves the stack pointer down, allocating a 16-byte frame.

This particular session was recorded on a build of the program with `n = 100` (the native run printed `Sum of numbers from 1 to 100 is 5050`), where `main` begins at `0x100b0`. Addresses differ from the `n = 5` build above because the generated code layout is different. Always check your own disassembly for the real addresses before using `until pc`.

---

## 9. Task 6: 64-bit Integer Ranges

On RV64 with the `lp64` ABI, `long long` is 64 bits. Two small programs print its limits.

### 9.1 Unsigned: `unsignedHighest.c`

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
file unsignedHighest.o
spike pk unsignedHighest.o
```

Output:

```
bbl loader
Highest number represented by unsigned long long int is 18446744073709551615
```


> **Portability caveat:** `pow(2,64)` returns a `double`. Subtracting 1 from 2⁶⁴ in double precision still yields 2⁶⁴ (the 1 is lost to rounding), and converting that out-of-range value to `unsigned long long` is undefined behaviour in C. It happened to print the correct maximum here because of how the compiler folded the constant, but the reliable ways to get this value are `ULLONG_MAX` from `<limits.h>`, or `~0ULL`.

### 9.2 Signed: `signedHighest.c`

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

```bash
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o signedHighest.o signedHighest.c
spike pk signedHighest.o
```

Output:

```
bbl loader
Highest number represented by signed long long int is 9223372036854775807
Lowest number represented by signed long long int is -9223372036854775808
```


### 9.3 Range comparison

| Type (64-bit) | Minimum | Maximum | Formula |
|---|---|---|---|
| `unsigned long long` | 0 | 18,446,744,073,709,551,615 | 0 to 2⁶⁴ − 1 |
| `long long` (signed, two's complement) | −9,223,372,036,854,775,808 | 9,223,372,036,854,775,807 | −2⁶³ to 2⁶³ − 1 |

Both types have 2⁶⁴ distinct values. Signed arithmetic spends one bit on the sign, so its maximum is roughly half the unsigned maximum.

Format specifiers: `%llu` for unsigned, `%lld` for signed. Using the wrong one is undefined behaviour.

---

## 10. Results Summary

| Program | Build target | Output |
|---|---|---|
| `sum1ton.c` (native `gcc`) | x86 host | `Sum of numbers from 1 to 5 is 15` |
| `sum1ton.c` (RISC-V on Spike) | RV64I, LP64, `-O1` | `Sum of numbers from 1 to 5 is 15` |
| `unsignedHighest.c` | RV64I, LP64, `-O1` | `18446744073709551615` |
| `signedHighest.c` | RV64I, LP64, `-O1` | `9223372036854775807` and `-9223372036854775808` |

Native and RISC-V results match, confirming the toolchain and simulator are set up correctly.

## 11. Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| `spike: command not found` | Spike is not on `PATH`. Add its install `bin` directory to `PATH`, or call it by full path. |
| `pk` not found or a Spike error about the program | Pass the full path to `pk`, for example `~/riscv_toolchain/riscv64-unknown-elf/bin/pk`. |
| Prompt appears on the same line as program output | The `printf` has no `\n`. Add one. |
| `Gtk-Message: Failed to load module "canberra-gtk-module"` | Harmless Leafpad warning about a missing sound module. It can be ignored. |
| `until pc` does not stop where expected | Addresses change between builds and optimisation levels. Re-run `objdump -d` and use the current address. |
| `undefined reference to 'pow'` when linking | Add `-lm` to the compile line. |
| `./sum1ton.o` fails on your host | A RISC-V ELF cannot run natively on x86. Use `spike pk sum1ton.o`. |

## 12. Key Takeaways

- The same C source produces different machine code per target. The RISC-V build ran correctly on Spike with identical output to the native build.
- `objdump -d` is the quickest way to connect C code to real instructions and to find `main` in the startup code (`_start` calls `main` and then `exit`).
- At `-O1`, constant inputs let the compiler fold the whole loop into a single `li a2,15`.
- RISC-V arguments travel in `a0` to `a7`. Stack frames are built with `addi sp,sp,-N` and torn down with `addi sp,sp,N`.
- 64-bit signed values span −2⁶³ to 2⁶³ − 1. Unsigned values span 0 to 2⁶⁴ − 1.
- Spike's debug mode (`-d`, `until pc`, `reg`) lets you watch architectural state change one instruction at a time.