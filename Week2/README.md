# WEEK 02 — DIGITAL DESIGN & RISC-V LAB

> **Complete practical documentation | Four experiments in one README**

This document contains all four Week 2 sections in one place. Each section follows the workflow:

**Objective → Theory → Design / Implementation → Truth tables or examples → Verification → Observations → Conclusion**

---

# SECTION 01 — FUNDAMENTAL LOGIC GATES

## 1.1 Objective

To understand the operation of fundamental logic gates, represent them using Boolean expressions, implement them using Verilog HDL, and verify their outputs for every possible input combination.

## 1.2 Introduction

Digital circuits process binary information. A binary signal has two possible logic values: 0 (LOW) and 1 (HIGH). A logic gate performs a Boolean operation on one or more inputs and produces an output.

Logic gates are the basic building blocks of digital systems such as processors, memory circuits, controllers, and arithmetic units.

## 1.3 Types of logic gates

### AND gate

The AND gate produces HIGH only when both inputs are HIGH.

- Boolean expression: `Y = A · B`
- Verilog operator: `&`
- Example: A=1, B=1 gives Y=1. All other combinations give 0.

### OR gate

The OR gate produces HIGH when at least one input is HIGH.

- Boolean expression: `Y = A + B`
- Verilog operator: `|`
- Example: A=0, B=1 gives Y=1.

### NOT gate

The NOT gate has one input and produces its complement.

- Boolean expression: `Y = Ā`
- Verilog operator: `~`
- Example: A=0 gives Y=1; A=1 gives Y=0.

### NAND gate

NAND is the complement of AND. Its output is LOW only when both inputs are HIGH.

- Boolean expression: `Y = (A · B)̅`
- Verilog: `~(A & B)`

### NOR gate

NOR is the complement of OR. Its output is HIGH only when both inputs are LOW.

- Boolean expression: `Y = (A + B)̅`
- Verilog: `~(A | B)`

### XOR gate

XOR produces HIGH when the inputs are different.

- Boolean expression: `Y = A ⊕ B`
- Verilog operator: `^`
- Used in adders and parity circuits.

### XNOR gate

XNOR produces HIGH when the inputs are equal.

- Boolean expression: `Y = (A ⊕ B)̅`
- Verilog: `~(A ^ B)`
- Used in equality checking.

## 1.4 Truth tables

### Two-input gates

| A | B | AND | OR | NAND | NOR | XOR | XNOR |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |

### NOT gate

| A | NOT A |
|---:|---:|
| 0 | 1 |
| 1 | 0 |

## 1.5 Boolean algebra and laws

Boolean algebra is the mathematical system used to describe and simplify digital logic.

| Law | Expression |
|---|---|
| Identity | A + 0 = A; A · 1 = A |
| Domination | A + 1 = 1; A · 0 = 0 |
| Idempotent | A + A = A; A · A = A |
| Complement | A + Ā = 1; A · Ā = 0 |
| Double complement | (Ā)̅ = A |
| Commutative | A+B = B+A; AB = BA |
| Associative | (A+B)+C = A+(B+C) |
| Distributive | A(B+C) = AB+AC |

### De Morgan's theorems

1. `(A · B)̅ = Ā + B̅`
2. `(A + B)̅ = Ā · B̅`

### Universal gates

NAND and NOR are called universal gates because any Boolean function can be implemented using only NAND gates or only NOR gates.

## 1.6 Verilog implementation

Save the following design as `logic_gates.v`.

```verilog
module logic_gates(
    input wire A, B,
    output wire and_y, or_y, not_a,
    output wire nand_y, nor_y, xor_y, xnor_y
);
    assign and_y  = A & B;
    assign or_y   = A | B;
    assign not_a  = ~A;
    assign nand_y = ~(A & B);
    assign nor_y  = ~(A | B);
    assign xor_y  = A ^ B;
    assign xnor_y = ~(A ^ B);
endmodule
```

### Testbench

```verilog
`timescale 1ns/1ps
module tb_logic_gates;
    reg A, B;
    wire and_y, or_y, not_a, nand_y, nor_y, xor_y, xnor_y;

    logic_gates dut(
        .A(A), .B(B),
        .and_y(and_y), .or_y(or_y), .not_a(not_a),
        .nand_y(nand_y), .nor_y(nor_y),
        .xor_y(xor_y), .xnor_y(xnor_y)
    );

    initial begin
        $display("A B | AND OR NOT NAND NOR XOR XNOR");
        $monitor("%b %b | %b %b %b %b %b %b %b",
                 A, B, and_y, or_y, not_a,
                 nand_y, nor_y, xor_y, xnor_y);
        A=0; B=0; #10;
        A=0; B=1; #10;
        A=1; B=0; #10;
        A=1; B=1; #10;
        $finish;
    end
endmodule
```

## 1.7 Gate diagrams

Conceptual signal-flow representation:

```text
A, B ---> [ AND ] ---> Y = A.B
A, B ---> [  OR ] ---> Y = A+B
A    ---> [ NOT ] ---> Y = NOT A
A, B ---> [NAND ] ---> Y = NOT(A.B)
A, B ---> [ NOR ] ---> Y = NOT(A+B)
A, B ---> [ XOR ] ---> Y = A XOR B
A, B ---> [XNOR ] ---> Y = NOT(A XOR B)
```

## 1.8 Simulation procedure

1. Create a Verilog project in the selected simulator.
2. Add the design and testbench files.
3. Set the testbench as the simulation top module.
4. Compile the files and correct any syntax errors.
5. Run the simulation.
6. Observe A, B, and all output signals in the waveform.
7. Compare the output values with the truth table.

## 1.9 Applications and observations

- AND: enable logic and masking.
- OR: combining control and request signals.
- NOT: signal inversion.
- NAND/NOR: universal logic implementation.
- XOR: addition and parity generation.
- XNOR: equality comparison.

**Expected observation:** AND is HIGH only for 11; OR is LOW only for 00; XOR is HIGH for unequal inputs; XNOR is HIGH for equal inputs. NAND and NOR are complements of AND and OR respectively.

## 1.10 Conclusion

Logic gates perform Boolean operations on binary inputs. Boolean expressions and truth tables describe their behaviour, while Verilog allows the gates to be implemented and simulated. Correct outputs must match the truth table for every input combination.

---

# SECTION 02 — COMBINATIONAL CIRCUIT DESIGN

## 2.1 Objective

To study combinational circuits and implement arithmetic and data-selection operations using Half Adders, Full Adders, Multiplexers, and multiplication-oriented hardware.

## 2.2 Introduction

A combinational circuit produces an output based only on its present input values. It does not store previous values and does not require a clock for state retention.

Examples include adders, subtractors, multiplexers, encoders, decoders, and comparators.

```text
Present inputs ---> Combinational logic ---> Outputs
```

## 2.3 Half Adder

A Half Adder adds two one-bit binary numbers A and B. It produces Sum and Carry.

**Boolean expressions**

- Sum: `S = A XOR B`
- Carry: `C = A AND B`

**Truth table**

| A | B | Sum | Carry |
|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

**Verilog code**

```verilog
module half_adder(
    input wire A, B,
    output wire Sum, Carry
);
    assign Sum = A ^ B;
    assign Carry = A & B;
endmodule
```

A Half Adder does not have a carry input, so it cannot directly include a carry from a previous addition stage.

## 2.4 Full Adder

A Full Adder adds three one-bit inputs: A, B, and carry-in (Cin). It produces Sum and carry-out (Cout).

**Boolean expressions**

- `Sum = A XOR B XOR Cin`
- `Cout = AB + ACin + BCin`

**Truth table**

| A | B | Cin | Sum | Cout |
|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

**Verilog code**

```verilog
module full_adder(
    input wire A, B, Cin,
    output wire Sum, Cout
);
    assign Sum = A ^ B ^ Cin;
    assign Cout = (A & B) | (A & Cin) | (B & Cin);
endmodule
```

### Half Adder versus Full Adder

| Feature | Half Adder | Full Adder |
|---|---|---|
| Inputs | 2 | 3 |
| Carry input | No | Yes |
| Outputs | Sum, Carry | Sum, Carry-out |
| Use | Simple one-bit addition | Multi-bit addition stages |

Several Full Adders can be connected to form a ripple-carry adder. The carry-out of one stage is connected to the carry-in of the next stage.

## 2.5 Multiplexer

A Multiplexer (MUX) is a data-selection circuit. It selects one of multiple input signals and transfers the selected signal to one output. Select lines determine which input is chosen.

### 2-to-1 MUX

Inputs are I0, I1 and select S.

- S=0: output Y=I0.
- S=1: output Y=I1.
- Boolean expression: `Y = (I0 · S̅) + (I1 · S)`

| S | Output |
|---:|---|
| 0 | I0 |
| 1 | I1 |

**Verilog code**

```verilog
module mux2to1(
    input wire I0, I1, S,
    output wire Y
);
    assign Y = S ? I1 : I0;
endmodule
```

### 4-to-1 MUX

A 4-to-1 MUX has four data inputs and two select lines.

| S1 | S0 | Output |
|---:|---:|---|
| 0 | 0 | I0 |
| 0 | 1 | I1 |
| 1 | 0 | I2 |
| 1 | 1 | I3 |

```verilog
module mux4to1(
    input wire [3:0] I,
    input wire [1:0] S,
    output wire Y
);
    assign Y = I[S];
endmodule
```

## 2.6 Pythagorean theorem as an arithmetic design exercise

For a right-angled triangle:

`a² + b² = c²`

where a and b are the perpendicular sides and c is the hypotenuse.

```text
        /|
       / | b
    c /  |
     /___|
       a
```

To calculate the hypotenuse:

`c = √(a² + b²)`

**Example:** Let a=3 and b=4.

- a² = 3 × 3 = 9
- b² = 4 × 4 = 16
- c² = 9 + 16 = 25
- c = √25 = 5

In hardware, multiplication blocks can calculate the squares and an adder can add them. A square-root unit or algorithm is then required to calculate c. Bit widths must be chosen to prevent overflow and unwanted truncation.

## 2.7 FPGA multiplication

An FPGA (Field-Programmable Gate Array) is a reconfigurable digital device. It contains configurable logic, routing resources, and often dedicated DSP blocks for arithmetic operations.

Multiplication can be mapped to logic cells or dedicated DSP resources depending on the FPGA, synthesis tool, and design.

**Binary multiplication example: 3 × 5**

```text
     0011   (3)
   x 0101   (5)
   ------
     0011
    0000
   1100
   ------
   1111     (15)
```

**Verilog code**

```verilog
module multiplier(
    input wire [3:0] A, B,
    output wire [7:0] Product
);
    assign Product = A * B;
endmodule
```

The result is 8 bits wide because the maximum unsigned 4-bit product is 15 × 15 = 225, which requires 8 bits.

**Design considerations**

- Select correct operand and output widths.
- Decide whether operands are signed or unsigned.
- Check overflow and truncation.
- Inspect synthesis reports to see whether DSP blocks or logic cells were used.
- Consider timing and hardware resource usage.

## 2.8 Block diagrams

```text
A, B ------> [ HALF ADDER ] ------> Sum, Carry

A, B, Cin -> [ FULL ADDER ] ------> Sum, Cout

I0, I1, S -> [ 2:1 MUX ] ---------> Y

A, B ------> [ MULTIPLIER ] ------> Product
```

## 2.9 Verification procedure

1. Add each circuit module to the HDL project.
2. Write a testbench for each circuit.
3. Apply every input combination for adders and MUX select lines.
4. Apply representative arithmetic values to the multiplier.
5. Compile and run the simulation.
6. Compare outputs with the truth tables and calculations.
7. If targeting an FPGA, inspect the synthesis and resource reports.

**Suggested test cases**

| Circuit | Test cases |
|---|---|
| Half Adder | 00, 01, 10, 11 |
| Full Adder | All eight A/B/Cin combinations |
| 2:1 MUX | Both data values for S=0 and S=1 |
| 4:1 MUX | Select 00, 01, 10, 11 |
| Multiplier | 0×0, 3×5, 15×15 |

## 2.10 Applications

- Adders: ALUs, counters, and address calculation.
- Multiplexers: bus selection and datapath routing.
- Multipliers: DSP and signal processing.
- Arithmetic circuits: numerical and scientific hardware.

## 2.11 Conclusion

Combinational circuits generate outputs from present inputs. Half and Full Adders perform binary addition, multiplexers select data, and multiplier circuits perform arithmetic multiplication. Truth tables and simulation test cases help verify their correctness.

---

# SECTION 03 — SEQUENTIAL CIRCUIT DESIGN

## 3.1 Objective

To understand sequential circuits, clocked storage, and state updates through Fibonacci sequence generation and validity-control exercises.

## 3.2 Introduction

A sequential circuit depends on current inputs and previously stored information. It uses storage elements such as latches and flip-flops to remember state.

Sequential circuits commonly use a clock to coordinate state changes.

```text
                  +----------------------+
Inputs ---------->| Combinational logic  |----> Outputs
                  +----------+-----------+
                             |
                             v
                      +-------------+
Clock --------------->| Registers   |
                      +------+------+
                             |
                             +---- feedback
```

## 3.3 Combinational versus sequential circuits

| Feature | Combinational | Sequential |
|---|---|---|
| Output depends on | Current inputs | Inputs and stored state |
| Memory | No | Yes |
| Clock | Not needed for state storage | Commonly used |
| Examples | Adder, MUX | Counter, register |

## 3.4 Clock and D flip-flop

A clock is a periodic signal used to coordinate operations in a sequential circuit.

A positive-edge-triggered D flip-flop captures the value at input D on the rising edge of the clock.

`At each rising edge: Q(next) = D`

Between active clock edges, Q retains its previous value.

### Reset

A reset initializes the circuit to a known state.

- **Synchronous reset:** takes effect at the active clock edge.
- **Asynchronous reset:** can take effect independently of the clock.

The reset style should follow the design specification.

## 3.5 Fibonacci sequence generator

The Fibonacci sequence is a series in which each term is the sum of the previous two terms.

`F(0)=0, F(1)=1, F(n)=F(n-1)+F(n-2)`

Sequence:

`0, 1, 1, 2, 3, 5, 8, 13, 21, 34, ...`

### Hardware concept

Two registers store the previous two terms:

- Register A stores the older value.
- Register B stores the latest value.
- At an enabled clock edge, A receives the old B value.
- B receives the sum of the old A and old B values.

```text
+-----------+          +---------+
| Register A|--------->|         |
+-----------+          |  Adder  |----> Next Register B
                       |         |
+-----------+          +---------+
| Register B|-------------------------> Next Register A
+-----------+
```

### Verilog implementation

```verilog
module fibonacci_generator(
    input wire clk,
    input wire reset,
    input wire enable,
    output reg [15:0] fib
);
    reg [15:0] prev;
    reg [15:0] curr;

    always @(posedge clk) begin
        if (reset) begin
            prev <= 16'd0;
            curr <= 16'd1;
            fib  <= 16'd0;
        end
        else if (enable) begin
            fib  <= prev;
            prev <= curr;
            curr <= prev + curr;
        end
    end
endmodule
```

Nonblocking assignments (`<=`) use the old register values to calculate the new state at the clock edge. The 16-bit registers have a limited range; large Fibonacci values will wrap around.

### Expected output sequence

| Enabled update | fib output |
|---:|---:|
| Reset | 0 |
| 1 | 0 |
| 2 | 1 |
| 3 | 1 |
| 4 | 2 |
| 5 | 3 |
| 6 | 5 |
| 7 | 8 |
| 8 | 13 |

The exact first displayed term depends on the output convention and testbench sampling point.

## 3.6 Validity signal

A valid signal indicates whether associated data is meaningful and can be consumed.

- valid=1: data is meaningful.
- valid=0: data should be ignored.
- The valid signal is control information; it does not itself carry the data.
- In a pipeline, valid bits can travel with instructions or data through the stages.

### Registered validity example

```verilog
module validity_register(
    input wire clk,
    input wire reset,
    input wire valid_in,
    output reg valid_out
);
    always @(posedge clk) begin
        if (reset)
            valid_out <= 1'b0;
        else
            valid_out <= valid_in;
    end
endmodule
```

This example delays the input valid indication by one active clock edge.

### Behaviour table

| Reset at clock edge | valid_in | valid_out after edge |
|---:|---:|---:|
| 1 | X | 0 |
| 0 | 0 | 0 |
| 0 | 1 | 1 |

In a ready/valid interface, a transfer normally occurs only when both ready and valid are asserted.

## 3.7 Testbench outline

```verilog
`timescale 1ns/1ps
module tb_fibonacci;
    reg clk = 0;
    reg reset = 1;
    reg enable = 0;
    wire [15:0] fib;

    fibonacci_generator dut(
        .clk(clk), .reset(reset),
        .enable(enable), .fib(fib)
    );

    always #5 clk = ~clk;

    initial begin
        #12 reset = 0;
        enable = 1;
        repeat (10) begin
            @(posedge clk);
            #1 $display("time=%0t fib=%0d", $time, fib);
        end
        $finish;
    end
endmodule
```

## 3.8 Simulation procedure

1. Add the design and testbench files to the simulator.
2. Select the testbench as the top module.
3. Compile and run the simulation.
4. Observe clock, reset, enable, and Fibonacci output.
5. Confirm that reset initializes the registers.
6. Confirm that the sequence advances only on enabled clock edges.
7. Observe valid_in and valid_out for the validity circuit.
8. Compare the waveform with the expected behaviour.

## 3.9 Important observations

- Registers store state between clock edges.
- Nonblocking assignments are generally used in clocked Verilog logic.
- Reset establishes a known initial state.
- Enable controls whether a state update occurs.
- Register width determines the representable range.
- A valid signal marks meaningful data.

## 3.10 Applications

- Counters and timers.
- Sequence generators.
- Pipeline registers.
- Digital control systems.
- Data buffering and interface control.

## 3.11 Conclusion

Sequential circuits store information and update state according to clock and control signals. The Fibonacci generator demonstrates register-based sequence generation, while the validity circuit shows how control information identifies meaningful data.

---

# SECTION 04 — RISC-V ARCHITECTURE & PIPELINING

## 4.1 Objective

To understand RISC-V processor organisation, the five-stage instruction pipeline, instruction flow, and pipeline hazards.

## 4.2 Introduction to RISC-V

RISC-V is an open Instruction Set Architecture (ISA). An ISA defines the instructions, registers, data types, and rules visible to software.

RISC-V uses a load-store design approach:

- Arithmetic and logical instructions normally operate on registers.
- Load instructions transfer data from memory to registers.
- Store instructions transfer data from registers to memory.

The ISA is a specification. A processor is a hardware implementation of that specification.

## 4.3 Major components of a processor

### Program Counter (PC)

Stores the address used to fetch the current or next instruction.

### Instruction memory

Supplies instruction bits to the processor.

### Control unit

Decodes instructions and generates control signals.

### Register file

Stores general-purpose registers used by instructions.

### ALU

Performs arithmetic, logical, and address-calculation operations.

### Data memory

Stores data used by load and store instructions.

### Immediate generator

Extracts and extends immediate values encoded in instructions.

### Pipeline registers

Store intermediate data and control signals between pipeline stages.

## 4.4 Five-stage pipeline

A common educational RISC pipeline contains five stages.

| Stage | Name | Function |
|---|---|---|
| IF | Instruction Fetch | Fetch instruction using PC |
| ID | Instruction Decode | Decode instruction and read registers |
| EX | Execute | Perform ALU operation or calculate address |
| MEM | Memory Access | Read/write data memory when required |
| WB | Write Back | Write result to destination register |

### Pipeline block diagram

```text
 PC
 |
 v
+------+    +------+    +------+    +------+    +------+
|  IF  |--->|  ID  |--->|  EX  |--->| MEM  |--->|  WB  |
+------+    +------+    +------+    +------+    +------+
   IF/ID       ID/EX      EX/MEM     MEM/WB
  pipeline    pipeline   pipeline   pipeline
  register    register   register   register
```

Each pipeline register stores the information required by the next stage.

## 4.5 Instruction timing

In an ideal five-stage pipeline, multiple instructions are processed at the same time in different stages.

| Instruction | Cycle 1 | Cycle 2 | Cycle 3 | Cycle 4 | Cycle 5 | Cycle 6 | Cycle 7 |
|---|---|---|---|---|---|---|---|
| I1 | IF | ID | EX | MEM | WB | | |
| I2 | | IF | ID | EX | MEM | WB | |
| I3 | | | IF | ID | EX | MEM | WB |

After filling the pipeline, an ideal pipeline can complete approximately one instruction per cycle. This improves throughput, but does not necessarily reduce the latency of one instruction.

For n instructions in an ideal k-stage pipeline:

`Total cycles = k + n - 1`

This assumes no stalls, flushes, or memory delays.

## 4.6 Pipeline hazards

A hazard is a condition that prevents an instruction from proceeding in the intended pipeline flow.

### Data hazard

A data hazard occurs when an instruction needs a result that a previous instruction has not yet made available.

Example:

```asm
add x5, x1, x2
sub x6, x5, x3
```

The second instruction needs the x5 result generated by the first instruction.

**Solutions:**

- Forwarding or bypassing sends a result directly from a later stage to a stage that needs it.
- Stalling pauses an instruction until the required data becomes available.
- Compiler scheduling may rearrange independent instructions when allowed.

A load-use dependency may still need a stall in a basic five-stage pipeline even when forwarding exists.

### Control hazard

A control hazard occurs when the next instruction address depends on a branch or jump decision.

Example:

```asm
beq x1, x2, target
```

The processor may fetch sequential instructions before it knows whether the branch is taken.

**Solutions:** branch prediction, stalling until the decision is known, or flushing wrong-path instructions after resolving the branch.

### Structural hazard

A structural hazard occurs when multiple operations need the same hardware resource at the same time.

Example: instruction fetch and data access may conflict if they share a single memory port.

**Solutions:** separate instruction and data memories, multi-ported resources, or stalling.

## 4.7 Hazard comparison

| Hazard | Cause | Example | Possible handling |
|---|---|---|---|
| Data | Operand dependency | Instruction uses earlier result | Forwarding or stall |
| Control | Branch changes instruction flow | Conditional branch | Prediction, stall, flush |
| Structural | Resource conflict | Shared memory port | Duplicate resource or stall |

## 4.8 Forwarding

Forwarding sends a result from a later pipeline stage directly to an earlier stage that needs it. This can avoid waiting for the register file write-back.

```text
+----------------+ 
| EX/MEM result  |------------------+
+----------------+                  |
                                    v
Register file ----------------> [Forwarding MUX] ---> ALU
                                    ^
+----------------+                  |
| MEM/WB result  |------------------+
+----------------+
```

Forwarding control compares source and destination register numbers. It selects the newest available matching result. RISC-V register x0 is hardwired to zero and is not a normal writable destination.

## 4.9 Stall, bubble, and flush

- **Stall:** Holds one or more pipeline stages so an instruction waits.
- **Bubble:** An empty or no-operation slot inserted into the pipeline.
- **Flush:** Invalidates instructions that must not execute, often after a branch redirects control flow.

A stall holds an instruction for later execution. A flush cancels an instruction. These operations have different purposes.

## 4.10 Example RISC-V instruction sequence

```asm
addi x1, x0, 5
addi x2, x0, 7
add  x3, x1, x2
sub  x4, x3, x1
```

Explanation:

1. `addi x1, x0, 5` places 5 in x1.
2. `addi x2, x0, 7` places 7 in x2.
3. `add x3, x1, x2` adds 5 and 7, placing 12 in x3.
4. `sub x4, x3, x1` subtracts 5 from 12, placing 7 in x4.

The third instruction depends on the first two. The fourth depends on the third. The pipeline must provide the correct operand values through forwarding, stalls, or both.

## 4.11 Simulation and verification

Useful signals to observe include:

- Program Counter and fetched instruction.
- Source and destination register numbers.
- Register-file read data and write-back data.
- ALU inputs and result.
- Pipeline-register contents.
- Branch decision and next-PC selection.
- Forwarding control signals.
- Stall and flush signals.
- Memory read and write controls.

Verification steps:

1. Confirm that instructions move through IF, ID, EX, MEM, and WB.
2. Check that register writes occur only when required.
3. Verify that data dependencies use the correct operand.
4. Confirm correct PC redirection for branches and jumps.
5. Confirm that wrong-path instructions are flushed when required.
6. Check that stalls hold the appropriate pipeline state.

## 4.12 Applications and importance

- Improves instruction throughput by overlapping execution.
- Forms the basis of many processor microarchitectures.
- Connects datapath design with control and timing.
- Helps explain processor performance and hazard handling.

## 4.13 Conclusion

RISC-V defines an open instruction-set architecture, while pipelining is one way to implement a processor. A five-stage pipeline overlaps instruction execution to improve throughput. Data, control, and structural hazards must be handled to preserve correct program behaviour.

---

# FINAL WEEK 02 SUMMARY

| Section | Main concepts covered |
|---|---|
| 01 — Logic Gates | AND, OR, NOT, NAND, NOR, XOR, XNOR, Boolean algebra, truth tables |
| 02 — Combinational Circuits | Half Adder, Full Adder, MUX, Pythagorean arithmetic, FPGA multiplication |
| 03 — Sequential Circuits | Clock, flip-flop, reset, Fibonacci sequence, validity signal |
| 04 — RISC-V Pipelining | Processor components, five pipeline stages, instruction flow, hazards, forwarding, stall, flush |

## Practical evidence checklist

Add genuine evidence from the actual simulator or design environment:

- [ ] Logic-gate Verilog source and testbench.
- [ ] Logic-gate truth-table verification and waveform.
- [ ] Half Adder and Full Adder source and waveforms.
- [ ] Multiplexer source and waveform.
- [ ] Pythagorean arithmetic implementation evidence, if implemented.
- [ ] FPGA multiplier source and synthesis/resource evidence, if performed.
- [ ] Fibonacci and validity source code and waveforms.
- [ ] RISC-V datapath/pipeline diagram and implementation evidence.
- [ ] Pipeline waveform showing instruction flow and hazard handling, if implemented.

**Documentation note:** Equations, truth tables, sample calculations, and conceptual diagrams in this README are learning material. They are not represented as screenshots or results from a simulator run. Add your own genuine screenshots in the appropriate section when the experiments are executed.

*Week 02 | Digital Design & RISC-V Lab*
