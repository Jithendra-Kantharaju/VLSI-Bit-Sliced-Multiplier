
# 8-bit Serial/Parallel Array Multiplier | Full-Custom ASIC Design

## Project Overview

This project presents the full-custom VLSI design of an **8 × 8-bit array multiplier** using the AMI 0.5 µm CMOS (C5N) technology.

The multiplier implements a modular bit-sliced architecture based on Carry Save Adders (CSAs) to reduce carry propagation delay during partial product accumulation. The design incorporates serial input and output interfaces to reduce external I/O requirements.

The multiplier core is integrated into a standard MOSIS TinyChip padframe, demonstrating a complete chip-level layout.

| Project Details | Description |
|---|---|
| Course | CDA 4213 / CIS 6930 CMOS-VLSI Design |
| Architecture | Carry Save Array Multiplier |
| Technology | AMI 0.5 µm CMOS (C5N) |
| Input | Two 8-bit operands |
| Output | 16-bit product |
| Design Methodology | Full-Custom ASIC Design |
| EDA Tools | Cadence Virtuoso, Cadence Spectre |
| Padframe | MOSIS TinyChip |
| Design Effort | Approximately 30 hours |
| Status | Prototype Verified |

## Design Objectives

- Design an 8 × 8-bit CMOS array multiplier at the transistor level.
- Develop reusable arithmetic and sequential logic cells.
- Reduce carry propagation delay using Carry Save Adders.
- Minimize external I/O requirements through serial communication.
- Implement hierarchical schematic and physical layout designs.
- Integrate the multiplier core into a standard ASIC padframe.

## System Architecture

```mermaid
flowchart TD
    A["Serial Input A"] --> SA["8-bit SIPO Register"]
    B["Serial Input B"] --> SB["8-bit SIPO Register"]

    SA --> PG["Partial Product Generation"]
    SB --> PG

    PG --> CSA["Carry Save Adder Array"]
    CSA --> FA["Final Carry Propagation"]
    FA --> P["16-bit Product"]

    P --> SR["16-bit PISO Register"]
    SR --> O["Serial Product Output"]

    CLK["Clock"] --> SA
    CLK --> SB
    CLK --> SR
    CTRL["Load / Shift Control"] --> SR
```

### Operating Principle

1. Two 8-bit operands are loaded serially into their respective input shift registers.
2. The input registers provide parallel operands to the multiplier core.
3. AND gates generate the partial products.
4. The Carry Save Adder array accumulates the partial products.
5. Final carry propagation produces the 16-bit multiplication result.
6. The output shift register captures and serializes the result.

## Key Features

### Bit-Sliced Architecture

- Modular architecture using reusable full adder and AND gate cells.
- Hierarchical design simplifies schematic development and physical layout.
- Regular cell arrangement supports scalability to larger operand widths.

### Carry Save Arithmetic

- Uses Carry Save Adders for partial product accumulation.
- Routes intermediate carries diagonally to subsequent rows.
- Avoids full-width carry propagation at every intermediate addition stage.
- Designed to improve arithmetic performance compared with conventional ripple-based accumulation.

### Serial Input and Output

- Two 8-bit Serial-In Parallel-Out (SIPO) shift registers.
- Serial operand loading over eight clock cycles.
- One 16-bit Parallel-In Serial-Out (PISO) shift register.
- Multiplexer-based load and shift control.
- Reduced external pin requirements.

### Full-Custom Physical Design

- Transistor-level CMOS circuit implementation.
- Custom arithmetic and sequential logic cells.
- Hierarchical schematic and layout integration.
- Chip-level integration with the MOSIS TinyChip padframe.
- Power, ground, clock, and signal pad connections with ESD protection structures.

## Design Gallery

### 1. Full Chip Layout

Final chip-level layout showing the multiplier core integrated into the MOSIS TinyChip padframe.

<p align="center">
  <img src="assets/8x8_padframe.jpg" alt="8-bit array multiplier ASIC padframe layout" width="85%">
</p>

### 2. Multiplier Core Layout

Physical layout of the 8 × 8-bit multiplier array, including arithmetic cells and shift register circuitry.

<p align="center">
  <img src="assets/8x8_layout.jpg" alt="8-bit array multiplier core layout" width="85%">
</p>

### 3. Arithmetic Logic Cells

Custom-designed transistor-level layouts for the fundamental arithmetic building blocks.

| Full Adder with AND Gate | CMOS Full Adder | AND Gate |
|:---:|:---:|:---:|
| <img src="assets/Full_Adder_with_AND_Gate.jpg" alt="Full adder with AND gate layout" width="250"> | <img src="assets/Full_Adder.jpg" alt="CMOS full adder layout" width="250"> | <img src="assets/And_Gate.jpg" alt="AND gate layout" width="250"> |

### 4. Multiplexer and Shift Register

Custom multiplexer and sequential logic layouts used for operand loading and product serialization.

| 2:1 Multiplexer | 8-bit Shift Register |
|:---:|:---:|
| <img src="assets/2-input_MUX.jpg" alt="2-to-1 multiplexer layout" width="250"> | <img src="assets/8-bit_Shift_Register.jpg" alt="8-bit shift register layout" width="450"> |

## Custom Components

| Component | Design Type | Description |
|---|---|---|
| Full Adder | Custom CMOS Cell | 28-transistor CMOS mirror adder implementation |
| AND Gate | Combinational Logic | Partial product generation |
| Full Adder with AND Gate | Bit-Slice Cell | Arithmetic building block for the multiplier array |
| 2:1 Multiplexer | Custom CMOS Cell | Transmission gate-based load and shift selection |
| 8-bit SIPO Register | Sequential Macro | Serial operand loading using cascaded D flip-flops |
| 16-bit PISO Register | Sequential Macro | Parallel product capture and serial output |
| 8 × 8 Multiplier | Arithmetic Core | Carry save-based partial product accumulation |
| MOSIS TinyChip Padframe | Chip-Level Integration | External I/O, power, ground, and clock connections |

## ASIC Design Methodology

```mermaid
flowchart TD
    A["Architecture and Specifications"]
    B["Transistor-Level Circuit Design"]
    C["Schematic Entry"]
    D["Functional Simulation"]
    E["Custom Cell Layout"]
    F["Hierarchical Multiplier Integration"]
    G["Padframe Integration"]
    H["Prototype Layout"]

    A --> B --> C --> D --> E --> F --> G --> H
```

The project follows a hierarchical full-custom design approach, beginning with fundamental CMOS logic cells and progressing toward the complete multiplier architecture and chip-level integration.

## Tools and Technologies

| Tool / Technology | Application |
|---|---|
| Cadence Virtuoso | Schematic capture and physical layout |
| Cadence Spectre | Transistor-level circuit simulation |
| AMI 0.5 µm CMOS | Semiconductor process technology |
| Cadence OpenAccess | Design database and cell libraries |
| MOSIS TinyChip | ASIC padframe integration |
| CMOS Logic | Arithmetic and sequential circuit implementation |

## Design Verification

The prototype verification scope focuses on the functional behavior of the multiplier architecture and its constituent circuit blocks.

Key verification areas include:

- Full adder and AND gate functionality.
- Partial product generation and accumulation.
- Input shift register operation.
- Output multiplexer and shift register operation.
- End-to-end multiplication functionality.

### Functional Reference Cases

The following cases provide reference values for validating unsigned 8-bit multiplication.

| Operand A | Operand B | Expected Decimal Output | Expected Hex Output |
|---:|---:|---:|---:|
| 0 | 255 | 0 | 0x0000 |
| 1 | 255 | 255 | 0x00FF |
| 5 | 7 | 35 | 0x0023 |
| 15 | 15 | 225 | 0x00E1 |
| 128 | 2 | 256 | 0x0100 |
| 255 | 255 | 65025 | 0xFE01 |

These values represent expected mathematical results for functional verification.

## Repository Structure

```text
.
├── assets/
│   ├── 8x8_padframe.jpg
│   ├── 8x8_layout.jpg
│   ├── Full_Adder_with_AND_Gate.jpg
│   ├── Full_Adder.jpg
│   ├── And_Gate.jpg
│   ├── 2-input_MUX.jpg
│   └── 8-bit_Shift_Register.jpg
├── src/
│   └── Cadence OpenAccess design libraries
└── README.md
```

## Reproducing the Design

### Prerequisites

- Cadence Virtuoso design environment.
- Cadence Spectre simulator.
- Compatible AMI 0.5 µm CMOS process libraries.
- Access to the MOSIS TinyChip padframe library.

### Steps

1. Clone or download this repository.
2. Extract the Cadence design libraries from the `src/` directory.
3. Configure the required CMOS technology libraries.
4. Open the design library in Cadence Virtuoso.
5. Inspect the component-level schematics and layouts.
6. Open the top-level multiplier design.
7. Configure simulation inputs and clock signals.
8. Compare the multiplier output with the expected reference values.

## Technical Skills Demonstrated

- Full-Custom VLSI and ASIC Design
- CMOS Transistor-Level Circuit Design
- Digital Arithmetic Architecture
- Carry Save Adder Architecture
- Combinational and Sequential Logic Design
- Hierarchical Schematic Design
- Physical Layout Design
- Circuit Simulation
- ASIC Padframe Integration
- Cadence EDA Tools

## Future Improvements

- Complete and document DRC and LVS verification results.
- Perform post-layout parasitic extraction and simulation.
- Characterize power consumption, propagation delay, and chip area.
- Evaluate performance across process, voltage, and temperature conditions.
- Compare Carry Save, Wallace Tree, and Dadda multiplier architectures.
- Extend the architecture to 16-bit and 32-bit multiplication.
- Explore AI-assisted circuit design and automated verification workflows.

## Academic Context

This project was developed as part of the CMOS-VLSI Design course at the University of South Florida, demonstrating the practical implementation of digital arithmetic circuits using full-custom semiconductor design methodologies.

## Author

**Jithendra Kantharaju**
