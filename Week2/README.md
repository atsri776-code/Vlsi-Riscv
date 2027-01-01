<div align="center">

# DIGITAL SYSTEMS & RISC-V DESIGN
### Week 02 | Laboratory Record and Technical Notes

**Logic Design** · **Combinational Systems** · **Sequential Systems** · **Processor Architecture**

</div>

---

> **DOCUMENT OVERVIEW**
>
> A consolidated technical record of the Week 02 laboratory topics. Each part combines the underlying concepts with equations, truth tables, HDL examples, functional diagrams and simulation evidence. Experimental observations should be recorded from the actual design output.

## Navigation

| Part | Topic | Coverage |
|---|---|---|
| **A** | [Fundamental Logic Gates](#logic-gates) | Boolean operations, truth tables, Boolean algebra, universal gates, Verilog and simulation |
| **B** | [Combinational Circuit Design](#combinational-design) | Half/Full Adders, MUX, Pythagorean arithmetic, FPGA multiplication and ripple-carry adder |
| **C** | [Sequential Circuit Design](#sequential-design) | Clock, D flip-flop, Fibonacci generator, validity signal, timing and verification |
| **D** | [RISC-V Architecture and Pipelining](#risc-v-architecture) | Processor datapath, five-stage pipeline, hazards, forwarding, stalls, flushes and performance |

---

---

<a id="logic-gates"></a>

## 01 | Fundamental Logic Gates

### 1.1 Introduction

Digital circuits use binary values: **0 (LOW)** and **1 (HIGH)**. A logic gate performs a Boolean operation on one or more inputs and produces a binary output. Logic gates are the basic building blocks of processors, memory, controllers, and arithmetic circuits.

### 1.2 Types of logic gates

| Gate | Boolean expression | Output condition |
|---|---|---|
| AND | `Y = A · B` | 1 only when both inputs are 1 |
| OR | `Y = A + B` | 1 when at least one input is 1 |
| NOT | `Y = Ā` | Complement of A |
| NAND | `Y = (A · B)̅` | 0 only when both inputs are 1 |
| NOR | `Y = (A + B)̅` | 1 only when both inputs are 0 |
| XOR | `Y = A ⊕ B` | 1 when inputs are different |
| XNOR | `Y = (A ⊕ B)̅` | 1 when inputs are equal |


### Circuit implementation evidence

The circuit view for each gate is documented independently.

<details>
<summary><strong>AND gate circuit diagram</strong></summary>

<img width="1600" height="1000" alt="AND gate circuit diagram" src="https://github.com/user-attachments/assets/9ab05983-cbce-4997-9e53-60d5da02c810" />


</details>

<details>
<summary><strong>OR gate circuit diagram</strong></summary>

<img width="1600" height="1000" alt="OR gate circuit diagram" src="https://github.com/user-attachments/assets/f4a3e5f4-c188-4d25-a4da-ceee84010ac8" />


</details>

<details>
<summary><strong>NOT gate circuit diagram</strong></summary>

<img width="1600" height="1000" alt="NOT gate circuit diagram" src="https://github.com/user-attachments/assets/14eaeb36-0fc6-4a9d-b374-b39f46504b0e" />


</details>

<details>
<summary><strong>NAND gate circuit diagram</strong></summary>

<img width="1600" height="1000" alt="NAND gate circuit diagram" src="https://github.com/user-attachments/assets/7acc3449-d170-403e-bef0-5a23dd7092bf" />


</details>

<details>
<summary><strong>NOR gate circuit diagram</strong></summary>

<img width="1600" height="1000" alt="NOR gate circuit diagram" src="https://github.com/user-attachments/assets/f83b9f38-a207-41ca-9075-714b58a47e18" />


</details>

<details>
<summary><strong>XOR gate circuit diagram</strong></summary>

<img width="1600" height="1000" alt="XOR gate circuit diagram" src="https://github.com/user-attachments/assets/5c957180-98de-49f3-ae50-3be076b544b8" />


</details>

<details>
<summary><strong>XNOR gate circuit diagram</strong></summary>

<img width="1600" height="1000" alt="XNOR gate circuit diagram" src="https://github.com/user-attachments/assets/2f3c7f1c-e260-4562-b174-8ee4ad896c06" />

</details>

```mermaid
flowchart LR
    A["Input A"] --> G1["AND"]
    B["Input B"] --> G1
    A --> G2["OR"]
    B --> G2
    A --> G3["XOR"]
    B --> G3
    A --> G4["NOT"]
    G1 --> O1["A · B"]
    G2 --> O2["A + B"]
    G3 --> O3["A ⊕ B"]
    G4 --> O4["Ā"]
```

NAND is the inverse of AND, NOR is the inverse of OR, and XNOR is the inverse of XOR.

### 1.3 Truth tables

#### Two-input gates

| A | B | AND | OR | NAND | NOR | XOR | XNOR |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |

#### NOT gate

| A | NOT A |
|---:|---:|
| 0 | 1 |
| 1 | 0 |

### 1.4 Boolean algebra

Boolean algebra is used to represent and simplify digital logic.

| Law | Expression |
|---|---|
| Identity | A + 0 = A; A · 1 = A |
| Domination | A + 1 = 1; A · 0 = 0 |
| Idempotent | A + A = A; A · A = A |
| Complement | A + Ā = 1; A · Ā = 0 |
| Double complement | (Ā)̅ = A |
| Commutative | A + B = B + A; AB = BA |
| Associative | (A + B) + C = A + (B + C) |
| Distributive | A(B + C) = AB + AC |

**De Morgan's theorems**

1. `(A · B)̅ = Ā + B̅`
2. `(A + B)̅ = Ā · B̅`

**Universal gates:** NAND and NOR are universal gates because any Boolean function can be built using only NAND gates or only NOR gates.

### 1.5 Verilog implementation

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

A testbench should apply the four input combinations: 00, 01, 10, and 11. Compare every output with the truth table.

### 1.6 Gate implementation using NAND and NOR

NAND and NOR are universal gates. The following identities show how to build the basic operations using only one type of universal gate.

| Required operation | NAND-only implementation |
|---|---|
| NOT A | A NAND A |
| A AND B | (A NAND B) NAND (A NAND B) |
| A OR B | (A NAND A) NAND (B NAND B) |

| Required operation | NOR-only implementation |
|---|---|
| NOT A | A NOR A |
| A OR B | (A NOR B) NOR (A NOR B) |
| A AND B | (A NOR A) NOR (B NOR B) |

#### Gate testbench example

```verilog
`timescale 1ns/1ps
module tb_logic_gates;
    reg A, B;
    wire and_y, or_y, not_a, nand_y, nor_y, xor_y, xnor_y;

    logic_gates dut(
        .A(A), .B(B), .and_y(and_y), .or_y(or_y),
        .not_a(not_a), .nand_y(nand_y), .nor_y(nor_y),
        .xor_y(xor_y), .xnor_y(xnor_y)
    );

    initial begin
        $monitor("A=%b B=%b AND=%b OR=%b NOT_A=%b NAND=%b NOR=%b XOR=%b XNOR=%b",
                 A, B, and_y, or_y, not_a, nand_y, nor_y, xor_y, xnor_y);
        A=0; B=0; #10;
        A=0; B=1; #10;
        A=1; B=0; #10;
        A=1; B=1; #10;
        $finish;
    end
endmodule
```


### Simulation evidence

Each waveform is provided separately to make the input/output transitions easy to inspect.

<details>
<summary><strong>AND gate simulation waveform</strong></summary>

<img width="1600" height="1000" alt="AND gate simulation waveform" src="https://github.com/user-attachments/assets/f2c9b2dc-7cb2-4d02-a0af-19778242478b" />


</details>

<details>
<summary><strong>OR gate simulation waveform</strong></summary>

<img width="1600" height="1000" alt="OR gate simulation waveform" src="https://github.com/user-attachments/assets/cb7136d4-daee-4f7f-90d7-8ac2403ad9d1" />


</details>

<details>
<summary><strong>NOT gate simulation waveform</strong></summary>

<img width="1600" height="1000" alt="NOT gate simulation waveform" src="https://github.com/user-attachments/assets/c58b1b0f-8413-4361-9970-08a8113fe5b4" />

</details>

<details>
<summary><strong>NAND gate simulation waveform</strong></summary>

<img width="1600" height="1000" alt="NAND gate simulation waveform" src="https://github.com/user-attachments/assets/735924ab-5963-4334-a9bc-ea1ef2b45cbb" />


</details>

<details>
<summary><strong>NOR gate simulation waveform</strong></summary>

<img width="1600" height="1000" alt="NOR gate simulation waveform" src="https://github.com/user-attachments/assets/55228f91-678b-4dea-9b03-7d3b5ffa8888" />


</details>

<details>
<summary><strong>XOR gate — simulation waveform</strong></summary>

<img width="1600" height="940" alt="XOR gate simulation waveform" src="https://github.com/user-attachments/assets/52bef94a-d076-452e-b0eb-107f4ea34a26" />

</details>

<details>
<summary><strong>XNOR gate simulation waveform</strong></summary>

<img width="1600" height="940" alt="XNOR gate simulation waveform" src="https://github.com/user-attachments/assets/6b2f7e01-9672-4efe-8b04-718b329aee30" />

</details>

- Confirm the design and testbench compile without errors.
- Apply all four input pairs.
- Check every output against the truth table.
- Inspect transitions in the waveform and label A, B, and all outputs.
- If an output differs, check the Boolean expression, operator, and port connection.

### 1.7 Applications

- **AND:** enabling signals and masking.
- **OR:** combining requests and control signals.
- **NOT:** signal inversion.
- **NAND / NOR:** implementing Boolean functions with universal gates.
- **XOR:** adders and parity generation.
- **XNOR:** equality checking.

**Conclusion:** Logic gates implement Boolean operations on binary inputs. Their behaviour can be verified using truth tables and HDL simulation.

---

---

<a id="combinational-design"></a>

## 02 | Combinational Circuit Design

### 2.1 Introduction

A combinational circuit produces outputs based only on its **present inputs**. It does not store previous values and does not require a clock for state retention.

```mermaid
flowchart LR
    I["Present inputs"] --> C["Combinational logic"]
    C --> O["Outputs"]
```

### 2.2 Half Adder

A Half Adder adds two one-bit inputs, A and B, and produces Sum and Carry.

**Equations**

- Sum: `S = A ⊕ B`
- Carry: `C = A · B`

**Half Adder circuit diagram**

<img width="1600" height="1000" alt="WhatsApp Image 2026-12-30 at 7 19 01 PM" src="https://github.com/user-attachments/assets/b482de93-abb3-4c73-b350-41264cb5ee15" />


**Makerchip waveform / simulation**

<img width="1600" height="1000" alt="Half Adder circuit diagram" src="https://github.com/user-attachments/assets/b40f8ddf-5b5b-4d1d-b788-c7caf950188c" />


**Block diagram**

```mermaid
flowchart LR
    A["A"] --> H["Half Adder"]
    B["B"] --> H
    H --> S["Sum"]
    H --> C["Carry"]
```

**Truth table**

| A | B | Sum | Carry |
|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

**Verilog**

```verilog
module half_adder(
    input wire A, B,
    output wire Sum, Carry
);
    assign Sum = A ^ B;
    assign Carry = A & B;
endmodule
```

A Half Adder has no carry input, so it cannot add a carry from a previous stage.

### 2.3 Full Adder

A Full Adder adds A, B, and an incoming carry (Cin). It produces Sum and carry-out (Cout).

**Equations**

- `Sum = A ⊕ B ⊕ Cin`
- `Cout = AB + ACin + BCin`

**Full Adder circuit diagram**

<img width="1600" height="1000" alt="Half Adder simulation waveform" src="https://github.com/user-attachments/assets/63cb2a56-1bb8-47c8-b779-0d822e499263" />


**Makerchip waveform / simulation**

<img width="1600" height="1000" alt="Full Adder circuit diagram" src="https://github.com/user-attachments/assets/a5579b71-36c6-43f7-81a8-1962653f653c" />


**Block diagram**

```mermaid
flowchart LR
    A["A"] --> F["Full Adder"]
    B["B"] --> F
    CI["Carry in"] --> F
    F --> S["Sum"]
    F --> CO["Carry out"]
```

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

**Verilog**

```verilog
module full_adder(
    input wire A, B, Cin,
    output wire Sum, Cout
);
    assign Sum = A ^ B ^ Cin;
    assign Cout = (A & B) | (A & Cin) | (B & Cin);
endmodule
```

#### Half Adder vs Full Adder

| Feature | Half Adder | Full Adder |
|---|---|---|
| Inputs | 2 | 3 |
| Carry input | No | Yes |
| Outputs | Sum, Carry | Sum, Carry-out |
| Main use | Simple one-bit addition | Multi-bit addition |

Multiple Full Adders can be connected to form a **ripple-carry adder**. The carry-out of one stage becomes the carry-in of the next stage.

### 2.4 Multiplexer (MUX)

A multiplexer selects one data input and transfers it to a single output. Select lines determine which input is chosen.

#### 2-to-1 MUX

- S=0 selects I0.
- S=1 selects I1.
- Equation: `Y = (I0 · S̅) + (I1 · S)`

```mermaid
flowchart LR
    I0["Input I0"] --> M["2:1 MUX"]
    I1["Input I1"] --> M
    S["Select S"] --> M
    M --> Y["Output Y"]
```

| S | Y |
|---:|---|
| 0 | I0 |
| 1 | I1 |

```verilog
module mux2to1(
    input wire I0, I1, S,
    output wire Y
);
    assign Y = S ? I1 : I0;
endmodule
```

**MUX circuit diagram**

<img width="1600" height="1000" alt="Full Adder simulation waveform" src="https://github.com/user-attachments/assets/3537410a-964a-4c44-96f3-26e2c9a2a602" />

**Makerchip waveform / simulation**

<img width="1600" height="1000" alt="2-to-1 Multiplexer circuit diagram" src="https://github.com/user-attachments/assets/2fb8ba51-e90f-41bc-a712-76e3f5367061" />


#### 4-to-1 MUX

A 4-to-1 MUX has four data inputs and two select lines.

| S1 | S0 | Selected input |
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

### 2.5 Pythagorean theorem — arithmetic design exercise

For a right-angled triangle:

`a² + b² = c²`

where a and b are the perpendicular sides and c is the hypotenuse.

```mermaid
flowchart TD
    A["Input side a"] --> SQ1["Square a: a × a"]
    B["Input side b"] --> SQ2["Square b: b × b"]
    SQ1 --> ADD["Add the squares"]
    SQ2 --> ADD
    ADD --> ROOT["Square root"]
    ROOT --> C["Hypotenuse c"]
```

**Example:** a=3, b=4.

- a² = 3 × 3 = 9
- b² = 4 × 4 = 16
- c² = 9 + 16 = 25
- c = √25 = 5

A hardware design can use two multipliers and an adder to calculate a²+b². A square-root unit or algorithm is needed to calculate c. Select bit widths carefully to avoid overflow and truncation.

**Pythagorean computation — experiment evidence**


<img width="1600" height="1000" alt="WhatsApp Image 2026-12-31 at 8 08 06 PM" src="https://github.com/user-attachments/assets/5aacb9ea-e038-425a-b88e-9feb8e89aa58" />


**FPGA multiplier circuit / design diagram**

<img width="950" height="596" alt="FPGAMultiplier_Diagram" src="https://github.com/user-attachments/assets/f5829a4c-e68b-4e7e-8ff7-1f01d1e5f097" />

**Makerchip waveform / simulation**

<img width="957" height="556" alt="FPGAMultiplier" src="https://github.com/user-attachments/assets/c3a9e1be-fa4d-40c4-8296-1205b41cd4d4" />

### 2.6 FPGA multiplication

An FPGA (Field-Programmable Gate Array) contains configurable logic, routing resources, and often dedicated DSP blocks for arithmetic. A synthesis tool may map multiplication to DSP blocks or general logic, depending on the device and design.

**Binary example: 3 × 5 = 15**

```text
     0011   (3)
   × 0101   (5)
   ------
     0011
    0000
   1100
   ------
   1111     (15)
```

**Verilog**

```verilog
module multiplier(
    input wire [3:0] A, B,
    output wire [7:0] Product
);
    assign Product = A * B;
endmodule
```

The product is 8 bits wide because the maximum unsigned 4-bit product is 15 × 15 = 225.

**Design points:** choose correct operand widths, decide signed or unsigned operation, check overflow, and inspect FPGA synthesis/resource reports when available.

### 2.7 Ripple-carry adder

A multi-bit ripple-carry adder connects Full Adders in series. Each stage adds one pair of bits and the carry from the previous stage.

```mermaid
flowchart LR
    C0["Cin"] --> FA0["Full Adder bit 0"]
    A0["A0"] --> FA0
    B0["B0"] --> FA0
    FA0 --> S0["S0"]
    FA0 --> C1["Carry 1"]
    C1 --> FA1["Full Adder bit 1"]
    A1["A1"] --> FA1
    B1["B1"] --> FA1
    FA1 --> S1["S1"]
    FA1 --> C2["Carry out"]
```

The carry must propagate from the least significant stage towards the most significant stage. This makes the circuit simple, but the delay increases as the number of bits increases.

### 2.8 Testbench example — adders

```verilog
`timescale 1ns/1ps
module tb_adders;
    reg A, B, Cin;
    wire hs, hc, fs, fc;

    half_adder ha(.A(A), .B(B), .Sum(hs), .Carry(hc));
    full_adder fa(.A(A), .B(B), .Cin(Cin), .Sum(fs), .Cout(fc));

    integer i;
    initial begin
        for (i=0; i<8; i=i+1) begin
            {A, B, Cin} = i;
            #10;
            $display("A=%b B=%b Cin=%b | HA: S=%b C=%b | FA: S=%b C=%b",
                     A, B, Cin, hs, hc, fs, fc);
        end
        $finish;
    end
endmodule
```

The Half Adder outputs are independent of Cin, so each A/B pair appears twice in this combined test.

### 2.9 Testbench example — MUX and multiplier

```verilog
`timescale 1ns/1ps
module tb_mux_multiplier;
    reg [3:0] I, A, B;
    reg [1:0] S;
    wire Y;
    wire [7:0] Product;
    integer i;

    mux4to1 mux(.I(I), .S(S), .Y(Y));
    multiplier mul(.A(A), .B(B), .Product(Product));

    initial begin
        I = 4'b1010;
        for (i=0; i<4; i=i+1) begin
            S = i; #10;
            $display("S=%b Y=%b", S, Y);
        end
        A=4'd3; B=4'd5; #10;
        $display("3 x 5 = %0d", Product);
        A=4'd15; B=4'd15; #10;
        $display("15 x 15 = %0d", Product);
        $finish;
    end
endmodule
```

**Important:** These testbenches are examples. Adjust module names and port names to match the actual design files in your project.

### 2.10 Verification

1. Test all four Half Adder input combinations.
2. Test all eight Full Adder combinations.
3. Test each MUX select combination.
4. Test multiplier examples such as 0×0, 3×5, and 15×15.
5. Compare simulation outputs with the truth tables and expected arithmetic results.

**Conclusion:** Adders perform binary addition, multiplexers select data, and multiplier hardware performs arithmetic multiplication. These are common building blocks of digital datapaths.

---

---

<a id="sequential-design"></a>

## 03 | Sequential Circuit Design

### 3.1 Introduction

A sequential circuit depends on present inputs and previously stored state. It uses storage elements such as flip-flops or registers. A clock commonly controls when the stored state changes.

```mermaid
flowchart TD
    I["Inputs"] --> L["Combinational logic"]
    L --> O["Outputs"]
    L --> R["State registers"]
    CLK["Clock"] --> R
    R --> L
```

### 3.2 Combinational vs Sequential circuits

| Feature | Combinational | Sequential |
|---|---|---|
| Output depends on | Present inputs | Present inputs and stored state |
| Memory | No | Yes |
| Clock | Not needed for state storage | Commonly used |
| Examples | Adder, MUX | Counter, register |

### 3.3 Clock and D flip-flop

A clock is a periodic signal used to coordinate state changes. A positive-edge-triggered D flip-flop captures D on the rising edge of the clock.

`Q(next) = D` at the active clock edge.

Between active edges, Q retains its previous value.

**Reset** initializes the circuit to a known state:

- Synchronous reset takes effect at the active clock edge.
- Asynchronous reset can take effect independently of the clock.

**Fibonacci TL-Verilog code and circuit diagram (combined screenshot)**


<img width="1600" height="1000" alt="2-to-1 Multiplexer simulation waveform" src="https://github.com/user-attachments/assets/50564b72-5ccf-4e12-9c2d-831f35e9fec1" />


**Fibonacci Makerchip simulation waveform**


<img width="1917" height="322" alt="Fibbonacci" src="https://github.com/user-attachments/assets/6d9bd0ee-e98b-4ac6-ba5f-80e2ada46728" />


### 3.4 Fibonacci sequence generator

The Fibonacci sequence is defined by:

`F(0)=0, F(1)=1, F(n)=F(n-1)+F(n-2)`

Sequence:

`0, 1, 1, 2, 3, 5, 8, 13, 21, 34, ...`

Two registers store the previous two terms. On each enabled clock edge, the older register receives the latest term, and the latest register receives the sum of the two old values.

```mermaid
flowchart LR
    P["Previous value"] --> ADD["Adder"]
    C["Current value"] --> ADD
    C --> NP["Next previous register"]
    ADD --> NC["Next current register"]
    CLK["Clock / Enable"] --> NP
    CLK --> NC
```

**Verilog example**

```verilog
module fibonacci_generator(
    input wire clk, reset, enable,
    output reg [15:0] fib
);
    reg [15:0] prev, curr;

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

Nonblocking assignments (`<=`) use the old register values at the clock edge. The example uses 16-bit registers, so values eventually wrap when the result exceeds the register range.

**Expected output pattern**

| Step | Output |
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

The first displayed term depends on when the testbench samples the output.

**Validity experiment — code, circuit diagram and waveform (combined screenshot)**


<img width="1600" height="1000" alt="FPGA multiplier circuit diagram" src="https://github.com/user-attachments/assets/a1f01408-757e-409c-ac8f-b141dc35ab52" />


### 3.5 Validity signal

A valid signal indicates whether the associated data is meaningful.

- valid=1: data is valid and can be consumed.
- valid=0: data should be ignored.
- The valid bit is control information; it does not contain the data itself.

**Registered validity example**

```verilog
module validity_register(
    input wire clk, reset, valid_in,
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

This circuit registers the input validity indication on the rising clock edge.

| Reset | valid_in | valid_out after edge |
|---:|---:|---:|
| 1 | X | 0 |
| 0 | 0 | 0 |
| 0 | 1 | 1 |

In a ready/valid interface, a transfer normally occurs when both ready and valid are asserted.

### 3.6 Timing and state diagrams

A sequential circuit must be understood over time. The following is a conceptual positive-edge-triggered D flip-flop timing relationship.

```mermaid
sequenceDiagram
    participant CLK as Clock
    participant D as Data input D
    participant Q as Stored output Q
    Note over CLK,Q: Q captures D at each rising clock edge
    CLK->>Q: Rising edge
    D->>Q: Value sampled
    Note over Q: Q holds the sampled value until next active edge
```

A reset should establish the initial state before normal operation. If reset is synchronous, it is sampled at the active clock edge; if asynchronous, it can assert independently of the clock.

#### Fibonacci state update

For old register values A and B, the next state is:

- A(next) = B
- B(next) = A + B

Both right-hand sides use the old values when nonblocking assignments are used in a clocked Verilog block.

### 3.7 Testbench example — Fibonacci and validity

```verilog
`timescale 1ns/1ps
module tb_sequential;
    reg clk = 0;
    reg reset = 1;
    reg enable = 0;
    reg valid_in = 0;
    wire [15:0] fib;
    wire valid_out;

    fibonacci_generator fg(
        .clk(clk), .reset(reset), .enable(enable), .fib(fib)
    );
    validity_register vr(
        .clk(clk), .reset(reset),
        .valid_in(valid_in), .valid_out(valid_out)
    );

    always #5 clk = ~clk;

    initial begin
        #12 reset = 0;
        enable = 1;
        valid_in = 1;
        repeat (9) begin
            @(posedge clk);
            #1 $display("time=%0t fib=%0d valid_out=%b", $time, fib, valid_out);
        end
        enable = 0;
        valid_in = 0;
        repeat (2) @(posedge clk);
        #1 $finish;
    end
endmodule
```

#### Simulation checklist

- Show clock, reset, enable, Fibonacci output, valid_in, and valid_out in the waveform.
- Confirm reset drives the outputs/state to their defined initial values.
- Confirm the Fibonacci state holds when enable is low.
- Confirm valid_out changes only on the active clock edge in this synchronous example.
- Check the sequence values in decimal and binary.

### 3.8 Verification

1. Generate a clock in the testbench.
2. Apply reset and confirm the registers start from known values.
3. Enable the Fibonacci generator and observe the sequence.
4. Disable enable and confirm the state holds.
5. Change valid_in and confirm valid_out updates on the active clock edge.
6. Compare the waveform with the expected behaviour.

**Conclusion:** Sequential circuits store information and update state in response to clock and control signals. Fibonacci generation demonstrates stateful arithmetic, while validity control marks meaningful data.

---

---

<a id="risc-v-architecture"></a>

## 04 | RISC-V Architecture and Pipelining

### 4.1 Introduction to RISC-V

RISC-V is an open Instruction Set Architecture (ISA). An ISA defines the instructions, registers, data types, and rules visible to software.

RISC-V follows a **load-store architecture**:

- Arithmetic and logical instructions generally operate on registers.
- Load instructions move data from memory to registers.
- Store instructions move data from registers to memory.

The ISA is the specification; a processor is a hardware implementation of that specification.

### 4.2 Major processor components

| Component | Function |
|---|---|
| Program Counter (PC) | Holds the address used for instruction fetching |
| Instruction memory | Supplies instructions |
| Control unit | Decodes instructions and generates control signals |
| Register file | Stores general-purpose registers |
| ALU | Performs arithmetic and logical operations |
| Data memory | Stores data used by load/store instructions |
| Immediate generator | Extracts and extends immediate values |
| Pipeline registers | Hold intermediate data and control between stages |

### Processor datapath — conceptual block diagram

The following diagram is included as a clear reference because a separate processor datapath screenshot was not available. It illustrates the main datapath flow in a simple educational RISC-V processor.

```mermaid
flowchart TB
    PC["Program Counter (PC)"] --> IM["Instruction Memory"]
    IM --> ID["Instruction Decode"]
    ID --> CU["Control Unit"]
    ID --> RF["Register File"]
    RF --> A["Read Data 1"]
    RF --> B["Read Data 2"]
    ID --> IMM["Immediate Generator"]
    A --> ALU["Arithmetic Logic Unit (ALU)"]
    B --> MUXA["ALU Operand Selection"]
    IMM --> MUXA
    MUXA --> ALU
    ALU --> ADDR["ALU Result / Memory Address"]
    ADDR --> DM["Data Memory"]
    B --> DM
    ALU --> WBMUX["Write-Back Selection"]
    DM --> WBMUX
    WBMUX --> RF
    PC --> NEXT["Next-PC Selection"]
    ALU --> NEXT
    NEXT --> PC
    CU -. "control signals" .-> ALU
    CU -. "memory control" .-> DM
    CU -. "write enable" .-> RF
```

### 4.3 Five-stage pipeline

A common educational RISC pipeline has five stages:

| Stage | Name | Main function |
|---|---|---|
| IF | Instruction Fetch | Fetch instruction using the PC |
| ID | Instruction Decode | Decode instruction and read registers |
| EX | Execute | Perform ALU operation or calculate address |
| MEM | Memory Access | Read or write data memory when needed |
| WB | Write Back | Write result to destination register |

**RISC-V pipeline experiment — code, pipeline diagram and waveform (combined screenshot)**


<img width="1600" height="1000" alt="FPGA multiplier simulation waveform" src="https://github.com/user-attachments/assets/ffbc878d-77ae-4b01-855e-28ff14fae765" />


#### Five-stage pipeline diagram

```mermaid
flowchart LR
    IF["IF - Instruction Fetch"] --> R1["IF/ID"]
    R1 --> ID["ID - Instruction Decode"]
    ID --> R2["ID/EX"]
    R2 --> EX["EX - Execute"]
    EX --> R3["EX/MEM"]
    R3 --> MEM["MEM - Memory Access"]
    MEM --> R4["MEM/WB"]
    R4 --> WB["WB - Write Back"]
```

Pipeline registers hold the data and control information needed by the next stage.

### 4.4 Instruction timing

In an ideal pipeline, different instructions occupy different stages during the same clock cycle.

| Instruction | C1 | C2 | C3 | C4 | C5 | C6 | C7 |
|---|---|---|---|---|---|---|---|
| I1 | IF | ID | EX | MEM | WB | | |
| I2 | | IF | ID | EX | MEM | WB | |
| I3 | | | IF | ID | EX | MEM | WB |

For n instructions in an ideal k-stage pipeline:

`Total cycles = k + n - 1`

This assumes no stalls, flushes, or memory delays. Pipelining improves **throughput**; it does not necessarily reduce the latency of an individual instruction.

### 4.5 Pipeline hazards

A hazard is a condition that prevents an instruction from proceeding in the intended pipeline flow.

#### Data hazard

A data hazard occurs when an instruction needs a value that an earlier instruction has not yet made available.

```asm
add x5, x1, x2
sub x6, x5, x3
```

The second instruction needs the x5 value produced by the first.

**Handling methods:** forwarding, stalling, and compiler instruction scheduling. A load-use dependency may still need a stall in a basic five-stage pipeline.

#### Control hazard

A control hazard occurs when the next instruction address depends on a branch or jump decision.

```asm
beq x1, x2, target
```

The processor may fetch sequential instructions before it knows whether the branch is taken.

**Handling methods:** branch prediction, stalling, and flushing incorrectly fetched instructions.

#### Structural hazard

A structural hazard occurs when two operations need the same hardware resource at the same time. For example, instruction fetch and data access may conflict if they share one memory port.

**Handling methods:** separate instruction and data memories, multi-ported resources, or stalling.

| Hazard | Cause | Common handling |
|---|---|---|
| Data | Operand dependency | Forwarding or stall |
| Control | Branch/jump changes instruction flow | Prediction, stall, flush |
| Structural | Hardware resource conflict | Duplicate resource or stall |

### 4.6 Forwarding

Forwarding (bypassing) sends a result from a later pipeline stage directly to an earlier stage that needs it. This can avoid waiting for register write-back.

```mermaid
flowchart LR
    EXMEM["EX/MEM result"] --> MUX["Forwarding MUX"]
    MEMWB["MEM/WB result"] --> MUX
    RF["Register file value"] --> MUX
    MUX --> ALU["ALU input"]
```

Forwarding control compares source-register numbers with destination-register numbers of older instructions and selects the newest available matching result. RISC-V register x0 is hardwired to zero and is not a normal writable destination.

### 4.7 Stall, bubble, and flush

- **Stall:** Holds one or more pipeline stages while an instruction waits.
- **Bubble:** An empty or no-operation slot inserted into the pipeline.
- **Flush:** Invalidates instructions that must not execute, often after a branch redirects control flow.

A stall delays an instruction so it can continue later. A flush cancels an instruction. They serve different purposes.

### 4.8 Instruction example

```asm
addi x1, x0, 5
addi x2, x0, 7
add  x3, x1, x2
sub  x4, x3, x1
```

1. The first instruction places 5 in x1.
2. The second instruction places 7 in x2.
3. The third instruction adds x1 and x2, producing 12 in x3.
4. The fourth instruction subtracts x1 from x3, producing 7 in x4.

The third instruction depends on the first two, and the fourth depends on the third. The pipeline must use the correct operand values through forwarding, stalls, or both.

### 4.9 RISC-V register and instruction basics

The base integer RISC-V register file contains 32 integer registers, named x0 through x31. Register x0 always reads as zero. The remaining registers are general-purpose; software conventions assign common roles such as return address, stack pointer, and argument registers.

| Register | Common ABI name | Typical role |
|---|---|---|
| x0 | zero | Constant zero |
| x1 | ra | Return address |
| x2 | sp | Stack pointer |
| x5–x7 | t0–t2 | Temporary registers |
| x8 | s0/fp | Saved register / frame pointer |
| x10–x17 | a0–a7 | Function arguments / return values |
| x18–x27 | s2–s11 | Saved registers |
| x28–x31 | t3–t6 | Temporary registers |

The exact available instruction set depends on the implemented RISC-V extensions. Common instruction groups include:

- **R-type:** register-register arithmetic and logical operations.
- **I-type:** immediate operations and loads.
- **S-type:** stores.
- **B-type:** conditional branches.
- **U-type:** upper immediate operations.
- **J-type:** unconditional jump with link.

#### Instruction-format overview

```mermaid
flowchart TD
    I["RISC-V instruction"] --> R["R-type: register operands"]
    I --> IM["I-type: immediate / load"]
    I --> S["S-type: store"]
    I --> B["B-type: conditional branch"]
    I --> U["U-type: upper immediate"]
    I --> J["J-type: jump"]
```

### 4.10 Pipeline stage responsibilities

| Stage | Typical work | Important values |
|---|---|---|
| IF | Select PC, fetch instruction, calculate sequential PC | PC, instruction, PC+4 |
| ID | Decode opcode, read registers, generate immediate and control | rs1, rs2, rd, immediate |
| EX | Select ALU operands, execute operation, calculate branch/address | ALU result, branch decision |
| MEM | Perform load/store access or pass result onward | memory address, write data, read data |
| WB | Select result and write destination register | write-back data, rd, RegWrite |

Not every instruction uses every stage in the same way. For example, an arithmetic instruction does not need a data-memory read, while a store does not write a result back to the register file.

### 4.11 Read-after-write dependency example

```asm
lw   x5, 0(x1)
add  x6, x5, x2
```

The ADD needs the value loaded into x5 by the previous instruction. In a basic five-stage pipeline, the load data may not be available early enough for the immediately following ADD's EX stage. A load-use stall is therefore commonly needed, followed by forwarding or register-file use when the data becomes available. Exact timing depends on the processor implementation.

### 4.12 Pipeline control and valid bits

Pipeline registers may carry a valid bit alongside instruction data and control signals. When a stage contains a bubble or a flushed instruction, its valid bit is cleared so that the instruction does not cause architectural side effects.

```mermaid
flowchart LR
    V1["IF/ID valid"] --> V2["ID/EX valid"]
    V2 --> V3["EX/MEM valid"]
    V3 --> V4["MEM/WB valid"]
```

A real design must coordinate valid bits with stall and flush controls. For example, a stall may hold a pipeline register, while a flush may clear the valid bit of a younger instruction.

### 4.13 Performance terms

- **Latency:** Time taken by one instruction to complete.
- **Throughput:** Number of instructions completed per unit time.
- **CPI:** Average clock cycles per instruction.
- **Ideal pipeline throughput:** After filling a simple five-stage pipeline, one instruction can ideally complete per cycle.
- **Real performance:** Reduced by stalls, branch penalties, cache misses, and other implementation effects.

**Additional RISC-V pipeline simulation waveform**


<img width="1600" height="1000" alt="Fibonacci TL-Verilog code and circuit diagram" src="https://github.com/user-attachments/assets/a7b35266-31a4-4f44-8922-3336b3373340" />


### 4.14 Verification

Useful signals to inspect in a processor simulation:

- PC and fetched instruction.
- Source and destination register numbers.
- Register-file read values and write-back data.
- ALU inputs and result.
- Pipeline-register contents.
- Branch decision and next-PC selection.
- Forwarding control signals.
- Stall and flush signals.
- Memory read/write controls.

Check that instructions advance through the five stages, register writes are correct, dependencies receive the correct data, and branch handling redirects or flushes the pipeline as intended.

**Conclusion:** RISC-V defines an open ISA, while pipelining is one possible processor implementation. The five-stage pipeline overlaps instruction execution to improve throughput. Data, control, and structural hazards must be handled to preserve correct execution.

---

## Key Learning Outcomes

By completing the topics and reviewing the associated circuit diagrams, HDL descriptions and simulation evidence in this document, the learner develops the following knowledge and practical skills.

### 1. Digital Logic Fundamentals

- Understand binary logic levels and explain how digital systems represent information using 0 and 1.
- Describe the operation of AND, OR, NOT, NAND, NOR, XOR and XNOR gates using Boolean expressions and truth tables.
- Apply Boolean algebra identities and De Morgan's theorems to simplify logic expressions.
- Recognize NAND and NOR as universal gates and construct basic logic functions using either gate family.
- Read Verilog descriptions of logic circuits and relate each assignment statement to its Boolean operation.
- Use simulation waveforms to verify output behaviour for all possible two-input combinations.

### 2. Combinational Circuit Design

- Distinguish combinational circuits from other digital circuit types by understanding that their outputs depend on present inputs.
- Explain and derive the Sum and Carry outputs of Half Adders and Full Adders.
- Understand how a multiplexer selects one of several input signals using select lines.
- Relate arithmetic expressions, such as the Pythagorean calculation, to a digital design and its expected output.
- Explain the basic role of multiplication hardware in an FPGA-based arithmetic design.
- Understand how carry propagates through a ripple-carry adder and how this affects its delay.
- Interpret circuit diagrams and simulation results to check whether a combinational design behaves as expected.

### 3. Sequential Circuit Design

- Explain the role of a clock in synchronizing state changes in a sequential digital system.
- Describe the operation of a D flip-flop and understand how it stores a one-bit value.
- Differentiate combinational logic from sequential logic in terms of state and timing.
- Understand how a Fibonacci sequence generator updates its stored values from one clock cycle to the next.
- Explain the purpose of a validity signal in indicating when generated data should be considered meaningful.
- Read timing diagrams and waveforms to relate clock edges, input changes, state updates and output behaviour.
- Use simulation evidence to verify expected state transitions and identify timing-related mistakes.

### 4. RISC-V Architecture and Pipelining

- Understand the purpose of an Instruction Set Architecture and identify key features of the RISC-V approach.
- Identify the major processor components, including the program counter, register file, ALU, control logic and memory interfaces.
- Describe the purpose of the five common pipeline stages: Instruction Fetch, Instruction Decode, Execute, Memory Access and Write Back.
- Explain how pipelining overlaps instruction execution to improve instruction throughput.
- Recognize structural, data and control hazards and describe how they can affect correct instruction execution.
- Explain forwarding, stalls, bubbles and flushes as techniques used to manage pipeline dependencies and control flow.
- Trace simple RISC-V instructions and understand how register dependencies influence pipeline behaviour.
- Identify useful processor signals in a simulation, including the PC, register values, ALU result, pipeline controls and memory signals.

### 5. Practical Design and Verification Skills

- Connect theoretical concepts with circuit-level implementations and HDL descriptions.
- Read and interpret block diagrams, truth tables, timing diagrams and simulation waveforms.
- Use testbench input sequences to exercise different operating conditions of a digital design.
- Compare observed simulation behaviour with expected Boolean, arithmetic or sequential results.
- Identify likely design errors by checking expressions, signal connections, timing and control conditions.
- Present technical work in a structured format with explanations and supporting design evidence.

**Overall outcome:** The learner gains a foundation in digital logic, combinational and sequential circuit design, HDL-based verification, and RISC-V processor pipelining. These concepts provide a basis for understanding and developing more complex digital systems.

<div align="center">

**WEEK 02 · DIGITAL SYSTEMS & RISC-V DESIGN**

*Technical notes · Design evidence · Simulation and verification*

</div>
