# Assignment 2 — Student-ID-Based Pipelined Arithmetic Using TL-Verilog

> **Course / Lab:** Digital Design and Computer Architecture  
> **Platform:** [Makerchip](https://makerchip.com/) · TL-Verilog  
> **Assignment:** 02

---

## 1. Objective

Design and simulate a personalized pipelined arithmetic circuit using **Transaction-Level Verilog (TL-Verilog)** in Makerchip. The arithmetic expression, pipeline depth, and input-valid control are selected from the digits of the student's ID.

The design must keep data and its corresponding valid signal aligned through every pipeline stage. The output is meaningful only when `valid_out = 1`.

## 2. Student-ID-Based Configuration

### 2.1 Student details

| Parameter | Value |
|---|---|
| Student ID | **[Enter your 5-digit Student ID]** |
| First digit | [d₁] |
| Second-last digit | [d₄] |
| Last digit | [d₅] |

### 2.2 Operand derivation

For Student ID `d₁d₂d₃d₄d₅`, the assignment defines the operands as:

| Operand | Derivation | Calculated value |
|---|---|---:|
| A | First two digits = `10d₁ + d₂` | [A] |
| B | Middle digit = `d₃` | [B] |
| C | Last two digits = `10d₄ + d₅` | [C] |
| D | Sum of all five digits | [D] |

### 2.3 Assigned arithmetic operation

The operation is selected using the **last digit** of the Student ID.

| Last digit | Assigned operation |
|---|---|
| 0, 1 | `Y = (A + B) × C` |
| 2, 3 | `Y = (A − B) × C` |
| 4, 5 | `Y = (A + B) × C + D` |
| 6, 7 | `Y = (A × B) + C` |
| 8, 9 | `Y = (A + B + C) × D` |

**Selected operation:** [Enter the operation assigned to your Student ID]

### 2.4 Required pipeline depth

The pipeline depth is selected using the **second-last digit**.

| Second-last digit | Required pipeline depth |
|---|---:|
| 0, 1, 2 | 2 stages |
| 3, 4, 5 | 3 stages |
| 6, 7, 8, 9 | 4 stages |

**Selected pipeline depth:** [2 / 3 / 4] stages

### 2.5 Valid-control condition

The valid-control behavior is selected using the **first digit**.

| First digit | Input acceptance condition |
|---|---|
| 0, 1, 2 | Accept input data every cycle |
| 3, 4, 5 | Accept input data on alternate cycles: `1, 0, 1, 0, ...` |
| 6, 7, 8, 9 | Accept input data only when `enable = 1` |

**Selected valid-control condition:** [Enter the assigned condition]

The valid signal must pass through the same number of pipeline stages as the data. The output must be treated as valid only when `valid_out = 1`.

---

## 3. Design Approach

The arithmetic expression is divided across the required number of pipeline stages. Intermediate results are registered between stages so that the computation progresses through the pipeline.

The implementation follows these principles:

1. Derive A, B, C, and D directly from the Student ID.
2. Implement only the arithmetic operation assigned by the last digit.
3. Distribute the arithmetic operations across the required pipeline stages.
4. Generate the input-valid condition according to the first digit.
5. Propagate the valid signal through every stage alongside the corresponding data.
6. Use signal widths that are sufficient for intermediate and final arithmetic values.
7. Consider the output meaningful only when `valid_out` is asserted.

### 3.1 Pipeline stage partitioning

Document the actual partitioning used in the Makerchip implementation.

| Stage | Operation / responsibility | Output or intermediate signal |
|---|---|---|
| Stage 1 | [Describe the first operation] | [Signal name] |
| Stage 2 | [Describe the next operation] | [Signal name] |
| Stage 3 | [If applicable] | [Signal name] |
| Stage 4 | [If applicable] | [Signal name] |

*Use only the rows corresponding to the pipeline depth assigned to your Student ID.*

### 3.2 Pipeline block diagram

Add the block diagram of the implemented design below.

<!-- Replace this placeholder with your pipeline block diagram. -->
**[Pipeline block diagram — upload image here]**

---

## 4. TL-Verilog Implementation

**Tool:** Makerchip  
**Language:** TL-Verilog

The complete TL-Verilog source code used for the design is included in the submission evidence below.

<!-- Add your final TL-Verilog source code here, or upload it as a separate file and link it. -->

```text
[Paste the complete, tested TL-Verilog source code here]
```

### 4.1 Implementation notes

- The arithmetic expression matches the operation assigned by the Student ID.
- The pipeline contains the required number of stages.
- The valid-control logic follows the assigned input acceptance condition.
- Valid information is propagated through all pipeline stages.
- Data and valid signals remain aligned.
- Signal widths are selected to prevent unintended arithmetic overflow.

---

## 5. Manual Calculation and Expected Result

Substitute the derived operand values into the assigned arithmetic expression and calculate the expected result independently.

| Parameter | Value |
|---|---:|
| A | [A] |
| B | [B] |
| C | [C] |
| D | [D] |
| Assigned expression | [Expression] |
| Expected output | [Calculated Y] |

**Manual calculation:**

```text
[Show the substitution of A, B, C and D into the assigned expression.]
[Show the intermediate calculation steps.]
[Final expected result: Y = ...]
```

The manually calculated result is used to verify the output produced by the TL-Verilog simulation.

---

## 6. Simulation Results

The design was implemented and simulated in Makerchip. Add the actual screenshots captured from your simulation in the relevant sections below.

### 6.1 Makerchip design / source view

<!-- Upload your actual Makerchip design screenshot and replace the path below. -->
![Makerchip TL-Verilog design](images/makerchip-design.png)

### 6.2 Simulation waveform

<!-- Upload your actual waveform screenshot and replace the path below. -->
![TL-Verilog simulation waveform](images/simulation-waveform.png)

### 6.3 Output verification

| Verification item | Expected behavior | Observed result |
|---|---|---|
| Arithmetic output | Matches the manually calculated Y | [Enter observed result] |
| Pipeline latency | Matches the configured pipeline depth | [Enter observed latency] |
| Input-valid behavior | Follows the assigned valid-control condition | [Enter observation] |
| Output-valid behavior | Asserted when the corresponding output is meaningful | [Enter observation] |
| Data-valid alignment | Data and valid signals correspond to the same transaction | [Enter observation] |

*The screenshots and observations in this section should represent the actual Makerchip simulation.*

---

## 7. Cycle-by-Cycle Pipeline Analysis

Explain how an accepted input transaction moves through the pipeline. Use the actual signal names and observed cycle numbers from the simulation.

| Clock cycle | Input / Stage 1 | Stage 2 | Stage 3 | Stage 4 | valid_out |
|---|---|---|---|---|---|
| Cycle 1 | [Input accepted / value] | — | — | — | [0/1] |
| Cycle 2 | [Next input] | [Previous transaction] | — | — | [0/1] |
| Cycle 3 | [Next input] | [Transaction] | [Transaction] | — | [0/1] |
| Cycle 4 | [Next input] | [Transaction] | [Transaction] | [Transaction] | [0/1] |

*Adjust the table to match the selected pipeline depth and actual valid-control pattern. Do not assume that every cycle contains a valid transaction.*

### Waveform explanation

Describe the following points with reference to the uploaded waveform:

1. When the input data is accepted according to the assigned valid-control condition.
2. How the input data and intermediate results move from one pipeline stage to the next.
3. How the valid signal is delayed and propagated through the pipeline.
4. When `valid_out` becomes high and why the output is meaningful at that point.
5. Whether the observed output agrees with the manual calculation.

---

## 8. Pipeline Partitioning Justification

Explain why the arithmetic expression was divided in the implemented way.

- **Stage allocation:** Describe the operation performed in each stage.
- **Sequential progression:** Explain how intermediate values are transferred between stages.
- **Latency:** Relate the number of pipeline stages to the output latency observed in simulation.
- **Valid alignment:** Explain how the valid signal follows the corresponding data.
- **Correctness:** Explain how the final output was checked against the manual calculation.

---

## 9. Conclusion

The student-ID-based pipelined arithmetic circuit was designed using TL-Verilog and simulated in Makerchip. The implementation follows the assigned arithmetic expression, pipeline depth, and valid-control condition. The simulation waveform is used to examine the movement of data and valid signals across the pipeline and to verify the final arithmetic result.

---

## 10. Learning Outcomes

After completing this assignment, the following concepts and practical skills are demonstrated:

- Deriving arithmetic operands and design constraints from a Student ID.
- Translating an arithmetic expression into a pipelined hardware architecture.
- Writing and understanding a TL-Verilog design in Makerchip.
- Dividing arithmetic operations across multiple pipeline stages.
- Understanding pipeline latency and the movement of intermediate data.
- Implementing input-valid control for continuous, alternate-cycle, or enable-based acceptance.
- Propagating valid signals through a pipeline while maintaining data-valid alignment.
- Selecting appropriate signal widths for arithmetic operations.
- Reading and interpreting simulation waveforms.
- Verifying hardware output against an independent manual calculation.
- Explaining pipeline partitioning and validating the behavior of a synchronous design.

---

**WEEK 02 · ASSIGNMENT 02**  
*Student-ID-Based Pipelined Arithmetic · TL-Verilog · Makerchip*
