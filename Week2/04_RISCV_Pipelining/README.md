# LAB 04 — RISC-V ARCHITECTURE & PIPELINING

**Domain:** Computer Architecture  
**Focus:** Processor organisation, pipeline stages, and hazards

## 1. Objective

To study the organisation of a RISC-V processor and understand how pipelining improves instruction throughput, along with the challenges caused by instruction dependencies.

## 2. RISC-V architecture overview

RISC-V is an open instruction-set architecture based on a load-store design approach. A processor implementation includes functional units that fetch, decode, execute, access memory, and update architectural state.

### Major components

- **Program Counter (PC):** Holds the address used for instruction sequencing.
- **Instruction memory:** Supplies instructions to the processor.
- **Control unit:** Coordinates operations based on the decoded instruction.
- **Register file:** Stores the processor's general-purpose registers.
- **ALU:** Performs arithmetic and logical operations.
- **Data memory:** Supports load and store operations.
- **Pipeline registers:** Hold intermediate information between pipeline stages.

## 3. Pipeline organisation

A common five-stage pipeline is described using the following stages:

| Stage | Name | Main responsibility |
|---|---|---|
| IF | Instruction Fetch | Fetch the instruction |
| ID | Instruction Decode | Decode and read required operands |
| EX | Execute | Perform the operation or calculate an address |
| MEM | Memory Access | Access data memory when required |
| WB | Write Back | Write the result to the register file |

Pipelining overlaps the processing of multiple instructions. This can improve throughput, although it requires mechanisms to manage dependencies and conflicts.

## 4. Pipeline hazards

A hazard is a condition that prevents an instruction from proceeding in the intended pipeline flow.

- **Data hazard:** An instruction depends on a result that is not yet available.
- **Control hazard:** The next instruction depends on a branch or control-flow decision.
- **Structural hazard:** Multiple operations require the same hardware resource at the same time.

Typical handling approaches include forwarding, stalling, and control-flow management. The method used depends on the processor design.

## 5. Design and simulation evidence

**Source code / implementation**

<!-- Add the pipeline implementation or source-code screenshot here. -->

**Pipeline diagram**

<!-- Add the pipeline diagram here. -->

**Waveform**

<!-- Add the pipeline simulation waveform here. -->

## 6. Observation record

Explain the instruction flow shown by the pipeline diagram and relate the waveform to the implementation. Record which pipeline behaviour or hazard-handling feature is demonstrated by the actual experiment.

## 7. Learning outcomes

After completing this lab, the learner should be able to:

- Identify the major components of a RISC-V processor.
- Explain the purpose of the common pipeline stages.
- Distinguish data, control, and structural hazards.
- Interpret pipeline diagrams and simulation evidence.

## 8. Conclusion

The exercise connects processor architecture concepts with pipeline operation. It provides a foundation for understanding how instructions move through a processor and why hazard-handling techniques are important in pipelined designs.

---
*Lab 04 | RISC-V Pipelining*
