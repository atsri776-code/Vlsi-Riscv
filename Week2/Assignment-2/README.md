# Assignment 02 | Student-ID-Based Pipelined Arithmetic Using TL-Verilog

**Design and Simulation Report**  
**HDL:** Transaction-Level Verilog (TL-Verilog) · **Simulation Platform:** Makerchip

---

## 1. Assignment Overview

### Objective

The objective of this assignment is to design and simulate a **Student-ID-based pipelined arithmetic circuit** using TL-Verilog in Makerchip. Each student's design is personalized: the Student ID determines the arithmetic expression, the number of pipeline stages, and the input-valid control method.

The completed design must produce the required arithmetic result while maintaining correct alignment between the data travelling through the pipeline and its associated valid signal. An output value is considered meaningful only when **`valid_out = 1`**.

### Design flow

1. Read the required digits from the five-digit Student ID.
2. Derive the four arithmetic operands (A, B, C and D).
3. Identify the assigned arithmetic expression.
4. Determine the required pipeline depth.
5. Implement the specified input-valid control.
6. Partition the arithmetic computation across the pipeline stages.
7. Implement and simulate the design in Makerchip.
8. Compare the simulated result with the manually calculated result and analyse the waveform.

---

## 2. Student-ID-Based Design Specification

### 2.1 Student information

| Design parameter | Assigned value |
|---|---|
| Student ID | **24153** |
| First digit (d₁) | 2 |
| Second-last digit (d₄) | 5 |
| Last digit (d₅) | 3 |

### 2.2 Derivation of arithmetic operands

Represent the five-digit Student ID as **d₁d₂d₃d₄d₅**. The operands are obtained using the exact rules given in the assignment.

| Operand | Derivation rule | Derived value |
|:--:|---|:--:|
| **A** | 10 × 2 + 4 | **24** |
| **B** | Middle digit: 1 | **1** |
| **C** | 10 × 5 + 3 | **53** |
| **D** | 2 + 4 + 1 + 5 + 3 | **15** |

**Substitution:**

- A = 10 × 2 + 4 = **24**
- B = 1 = **1**
- C = 10 × 5 + 3 = **53**
- D = 2 + 4 + 1 + 5 + 3 = **15**

### 2.3 Selection of the arithmetic operation

The **last digit (d₅)** selects the arithmetic expression. The assigned expression must be implemented without changing the operation.

| Last digit | Required arithmetic expression |
|:--:|---|
| 0 or 1 | Y = (A + B) × C |
| 2 or 3 | Y = (A − B) × C |
| 4 or 5 | Y = (A + B) × C + D |
| 6 or 7 | Y = (A × B) + C |
| 8 or 9 | Y = (A + B + C) × D |

**Selected operation:** **Y = (A − B) × C**

### 2.4 Selection of pipeline depth

The **second-last digit (d₄)** determines the required number of pipeline stages.

| Second-last digit | Required pipeline depth |
|:--:|:--:|
| 0, 1 or 2 | 2 stages |
| 3, 4 or 5 | 3 stages |
| 6, 7, 8 or 9 | 4 stages |

**Selected pipeline depth:** **3 stages**

The arithmetic computation must be distributed across the selected number of stages. Intermediate results are carried forward through the pipeline so that the design can process transactions in a staged manner.

### 2.5 Selection of input-valid control

The **first digit (d₁)** determines when new input data is accepted.

| First digit | Required input-valid behaviour |
|:--:|---|
| 0, 1 or 2 | Accept input data every clock cycle. |
| 3, 4 or 5 | Accept input data on alternate cycles: 1, 0, 1, 0, ... |
| 6, 7, 8 or 9 | Accept input data only when `enable = 1`. |

**Selected valid-control method:** **Accept input data every clock cycle** (continuous input acceptance).

The input-valid condition identifies cycles in which a new transaction is accepted. Its valid information must travel through the pipeline with that transaction. Therefore, the output-valid signal must identify the exact cycle in which the corresponding output data is available.

---

## 3. Pipelined Architecture and Design Methodology

### 3.1 Understanding the pipeline

A pipeline divides a computation into multiple sequential stages. Instead of completing the entire arithmetic expression in one stage, the design performs a portion of the computation at each stage and passes the intermediate result to the next stage.

For this assignment:

- **Input:** The operands A, B, C and D, together with the input-valid control.
- **Processing stages:** The assigned arithmetic expression is divided into the required number of stages.
- **Intermediate data:** Each stage produces or forwards the value required by the following stage.
- **Valid propagation:** The valid information advances with the corresponding transaction.
- **Output:** The final arithmetic result is meaningful when `valid_out = 1`.

Pipeline stages must be arranged so that an intermediate result is not used before it is available. The number of stages must match the Student-ID-based requirement.

### 3.2 Pipeline stage allocation

Complete this table according to the actual TL-Verilog implementation. The stage descriptions should identify the operation performed and the intermediate value passed forward.

| Pipeline stage | Arithmetic operation / responsibility | Result forwarded |
|---|---|---|
| Stage 1 (@0) | Load the constant operands A, B, C and D and assert the input-valid signal. | A, B, C, D and valid_in |
| Stage 2 (@1) | Subtract B from A. | diff = A − B = 23; valid_1 |
| Stage 3 (@2) | Multiply the subtraction result by C and propagate the valid signal. | Y = diff × C = 1219; valid_out |

*Retain only the stages used in the assigned design. Do not add or remove stages from the required pipeline depth.*

### 3.3 Pipeline architecture diagram

The submitted Makerchip DIAGRAM in Section 6.1 shows the input stage (@0), subtraction stage (@1), multiplication stage (@2), and the associated valid-signal path.

---

## 4. TL-Verilog Design and Implementation

### 4.1 Development environment

| Item | Description |
|---|---|
| Design language | Transaction-Level Verilog (TL-Verilog) |
| Development and simulation platform | Makerchip |
| Design type | Student-ID-based pipelined arithmetic circuit |
| Pipeline depth | **3 stages** |
| Input control | **Accept input every cycle** |

### 4.2 Implementation explanation

The TL-Verilog design implements the arithmetic expression selected from the Student ID. The computation is organised into the required pipeline stages, with intermediate values passed between stages.

The implementation must address the following design requirements:

1. **Operand assignment:** Use the calculated values of A, B, C and D derived from the Student ID.
2. **Arithmetic functionality:** Implement the exact expression assigned by the last digit.
3. **Pipeline organisation:** Distribute the arithmetic operations across the required number of stages.
4. **Input acceptance:** Apply the valid-control behaviour assigned by the first digit.
5. **Valid propagation:** Carry the valid information through all pipeline stages.
6. **Data-valid alignment:** Ensure that each output-valid indication belongs to the corresponding output transaction.
7. **Signal width:** Select sufficient widths for operands, intermediate calculations and the final result to avoid unintended overflow.

### 4.3 Complete TL-Verilog source code

<img width="1600" height="1000" alt="Makerchip TL-Verilog source code for Student ID 24153" src="https://github.com/user-attachments/assets/6be14169-e38f-4eac-bb1c-873fec0ab727" />

The following is the source used for the submitted simulation.

```text
\m5_TLV_version 1d: tl-x.org
\m5

\SV
   m5_makerchip_module

\TLV
   |calc
      @0
         // Student ID: 24153
         // A = 24, B = 1, C = 53, D = 15
         // Operation: Y = (A - B) * C
         // Pipeline: 3 stages

         // Input values
         $A[7:0] = 8'd24;
         $B[7:0] = 8'd1;
         $C[7:0] = 8'd53;
         $D[7:0] = 8'd15;

         // Input validity
         $valid_in = 1'b1;

      @1
         // Stage 2: Subtraction
         $diff[7:0] = $A - $B;
         $valid_1 = $valid_in;

      @2
         // Stage 3: Multiplication
         $Y[15:0] = {8'b0, $diff[7:0]} * {8'b0, $C[7:0]};
         $valid_out = $valid_1;

   // Simulation status
   *passed = *cyc_cnt > 40;
   *failed = 1'b0;

\SV
endmodule
```


### 4.4 Design screenshot

The completed three-stage design architecture is shown in the DIAGRAM screenshot in Section 6.1.

---

## 5. Manual Arithmetic Calculation

Before checking the simulation, calculate the expected output using the derived operand values. This provides an independent reference for verifying the arithmetic implementation.

### 5.1 Operand summary

| Operand / parameter | Value |
|---|---:|
| A | **24** |
| B | **1** |
| C | **53** |
| D | **15** |
| Selected expression | **Y = (A − B) × C** |

### 5.2 Step-by-step calculation

**Assigned expression:**

```text
Y = (A − B) × C
```

**Substitution of operands:**

```text
Y = (24 − 1) × 53
```

**Intermediate calculation:**

```text
Y = 23 × 53
Y = 23 × (50 + 3)
Y = 1150 + 69
```

**Expected final result:**

```text
Y = 1219
```

The final value obtained manually is the reference value for checking the output of the Makerchip simulation.

---

## 6. Simulation and Waveform Analysis

The design is simulated in Makerchip to examine its arithmetic behaviour, pipeline progression and valid-signal timing. Insert the actual screenshots captured from the completed simulation in the spaces below.

### 6.1 Makerchip DIAGRAM view

<img width="1600" height="1000" alt="image" src="https://github.com/user-attachments/assets/be94499f-d7b5-437f-806d-db530e0c1a41" />


### 6.2 Simulation waveform

<img width="1600" height="1000" alt="image" src="https://github.com/user-attachments/assets/739781b9-9787-41c9-a997-ef43a71c5e57" />




### 6.3 Interpretation of the waveform

The submitted waveform provides the following observations:

- **Input operands:** A = 24 (hex `18`), B = 1 (hex `01`), C = 53 (hex `35`) and D = 15 (hex `0F`).
- **Subtraction result:** The waveform shows `diff = 23` (hex `17`).
- **Final result:** The output is `Y = 1219` (hex `4C3`).
- **Input acceptance:** `valid_in` remains asserted, matching the requirement to accept input every cycle.
- **Valid propagation:** The valid indication advances through `valid_1` and `valid_out` along with the pipeline data.
- **Output availability:** The final result is considered valid when `valid_out` is asserted.

### 6.4 Simulation verification summary

| Verification parameter | Expected behaviour | Actual simulation observation |
|---|---|---|
| Arithmetic result | Must match the manually calculated result | **1219 (hex 4C3)** |
| Pipeline progression | Must follow the assigned stage count | Three stages: @0, @1 and @2 |
| Input-valid control | Must follow the assigned acceptance pattern | `valid_in` is asserted continuously |
| Output-valid signal | Must indicate when output data is meaningful | `valid_out` is propagated to the output stage |
| Data-valid alignment | Valid indication must correspond to the correct transaction | Valid signals progress through `valid_in`, `valid_1` and `valid_out` |

The waveform confirms the expected arithmetic value. Interpret the output as a valid transaction only when `valid_out = 1`.

---

## 7. Cycle-by-Cycle Pipeline Operation

A cycle-by-cycle explanation demonstrates how an accepted transaction moves through the pipeline. Use the actual signal names, values and clock-cycle observations from the Makerchip waveform.

### 7.1 Pipeline tracking table

The waveform shows continuous input acceptance and the progression of the valid indication through the three stages. The table below describes the logical progression after reset; exact cycle numbering depends on the waveform cursor position.

| Pipeline progression | Input / stage activity | Valid signal |
|---|---|---|
| Stage @0 | Accept A = 24, B = 1, C = 53 and D = 15 | `valid_in` |
| Stage @1 | Calculate `diff = 24 − 1 = 23` | `valid_1` |
| Stage @2 | Calculate `Y = 23 × 53 = 1219` | `valid_out` |
| Steady operation | A new input is accepted every cycle; earlier transactions continue through the pipeline | Valid indication advances with each transaction |

### 7.2 Explanation of data and valid-signal movement

1. **Input stage (@0):** The design assigns A = 24, B = 1, C = 53 and D = 15. Since the first Student-ID digit is 2, `valid_in` is asserted for continuous input acceptance.
2. **Subtraction stage (@1):** The circuit calculates `diff = A − B = 24 − 1 = 23`. The input-valid indication is propagated as `valid_1`.
3. **Multiplication stage (@2):** The circuit calculates `Y = diff × C = 23 × 53 = 1219`. The valid indication is propagated as `valid_out`.
4. **Verification:** The waveform displays `diff = 17` in hexadecimal and `Y = 4C3` in hexadecimal, corresponding to decimal values 23 and 1219 respectively.

---

## 8. Justification of Pipeline Partitioning

The arithmetic expression must be divided across the number of stages specified by the Student ID. Explain the implemented partitioning using the following points:

- **Operation distribution:** Explain why each arithmetic operation or intermediate calculation is assigned to its particular stage.
- **Intermediate results:** Describe how each stage generates the value required by the next stage.
- **Required depth:** Show that the implementation uses the assigned two, three or four pipeline stages.
- **Valid-signal synchronisation:** Explain how the valid signal is propagated to preserve its association with the corresponding data.
- **Result verification:** Relate the final valid output to the independently calculated expected result.

In the submitted design, the first stage captures the operands, the second stage performs subtraction, and the third stage performs multiplication. This partition follows the required three-stage depth and makes the intermediate subtraction result available to the multiplication stage. The valid signal is propagated alongside the data so that the output is interpreted only when `valid_out` is asserted.

---

## 9. Conclusion

This assignment applies pipelined arithmetic design using TL-Verilog in the Makerchip environment. The Student ID provides the parameters needed to determine the operands, arithmetic expression, pipeline depth and input-valid behaviour. The design is organised into the required pipeline stages, and the valid signal is propagated alongside the associated data. The manual calculation and simulation waveform together provide the basis for verifying arithmetic correctness and understanding the cycle-by-cycle operation of the circuit.

---

## 10. Learning Outcomes

On completing this assignment, the following knowledge and practical skills are developed:

- **Student-ID-based hardware specification:** Derive arithmetic operands and design constraints systematically from a five-digit Student ID.
- **Arithmetic hardware design:** Translate a specified mathematical expression into a hardware-oriented arithmetic datapath.
- **TL-Verilog development:** Develop and simulate a pipelined design using Transaction-Level Verilog in Makerchip.
- **Pipeline architecture:** Divide a computation into the required number of sequential stages and understand the role of intermediate results.
- **Pipeline timing:** Analyse how data progresses through successive stages and relate the stage count to output latency.
- **Valid-control implementation:** Apply continuous, alternate-cycle or enable-controlled input acceptance as specified.
- **Data-valid synchronisation:** Maintain correct alignment between transaction data and its valid information throughout the pipeline.
- **Arithmetic correctness:** Choose suitable signal widths and verify the final result against an independent manual calculation.
- **Waveform interpretation:** Read simulation waveforms to identify input acceptance, stage progression and valid output cycles.
- **Design justification:** Explain the selected pipeline partitioning and support the explanation with simulation observations.

---

**WEEK 02 · ASSIGNMENT 02**  
*Pipelined Arithmetic Design | TL-Verilog | Makerchip*
