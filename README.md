# Design and Verification of Asynchronous FIFO

## Overview

This project implements the RTL Design and SystemVerilog Verification of an **Asynchronous FIFO (First-In First-Out)** memory. The FIFO safely transfers data between two independent clock domains using **Gray-code pointers** and **two-stage synchronizers**, preventing metastability during clock domain crossing (CDC).

A self-checking verification environment has been developed using SystemVerilog to validate FIFO functionality under multiple operating scenarios.

---

## FIFO Specifications

| Parameter | Value |
|---|---|
| FIFO Type | Asynchronous FIFO |
| Data Width | 8 bits |
| FIFO Depth | 8 locations |
| Total Storage Capacity | 64 bits (8 bytes) |
| Address Width | 3 bits |
| Pointer Width | 4 bits |
| Write Clock | Independent, 100 MHz |
| Write Clock Period | 10 ns |
| Read Clock | Independent, 33.33 MHz |
| Read Clock Period | 30 ns |
| Clock Ratio | 3:1 (Write : Read) |
| Write Reset | Active-low (`wrst_n`) |
| Read Reset | Active-low (`rrst_n`) |
| Reset Release | Write: 20 ns, Read: 27 ns |
| Pointer Encoding | Gray Code |
| Synchronization | Two-stage synchronizer |
| Verification | SystemVerilog layered testbench |

---

## Project Features

- RTL implementation of Asynchronous FIFO
- Independent Read and Write Clock Domains
- Gray Code Pointer Generation
- Two-Stage Synchronizers for CDC
- Full Flag Generation
- Empty Flag Generation
- Pointer Wrap-Around Handling
- Parameterized Design
- Modular RTL Architecture
- Self-Checking Verification Environment
- Directed and Random Testcases

---

## Directory Structure

```
Design-Verification-of-Asynchronous-FIFO
│
├── rtl
│   ├── design.sv
│   ├── synchroniser.v
│   ├── wptr_full.v
│   ├── rptr_empty.v
│   └── top_asynch_fifo.sv
│
├── tb
│   ├── fifo_transaction.sv
│   ├── generator.sv
│   ├── fifo_driver.sv
│   ├── fifo_monitor.sv
│   ├── fifo_scoreboard.sv
│   ├── fifo_environment.sv
│   └── testbench.sv
│
├── testcases
│   ├── write_only.sv
│   ├── read_only.sv
│   ├── write_read.sv
│   ├── write_single.sv
│   ├── write_full.sv
│   ├── read_empty.sv
│   ├── pointer_wrap_around.sv
│   ├── fifo_reset.sv
│   ├── test_random.sv
│   ├── alternate_write_read.sv
│   └── write_faster_than_read.sv
│
└── README.md
```

---

## RTL Architecture

The Asynchronous FIFO consists of five main functional blocks:

1. FIFO Memory
2. Write Pointer and Full Logic
3. Read Pointer and Empty Logic
4. Read-to-Write Synchronizer
5. Write-to-Read Synchronizer

### Architecture Diagram

```mermaid
flowchart TB
    WCLK["Write Clock Domain"]
    RCLK["Read Clock Domain"]

    WP["Write Pointer and Full Logic"]
    RP["Read Pointer and Empty Logic"]

    MEM["FIFO Memory<br/>8 Locations x 8 Bits"]

    SYNC1["Read-to-Write Synchronizer"]
    SYNC2["Write-to-Read Synchronizer"]

    WCLK --> WP
    RCLK --> RP

    WP -->|"Write Address"| MEM
    RP -->|"Read Address"| MEM

    WP -->|"Write Enable and Data"| MEM
    MEM -->|"Read Data"| RP

    RP -->|"Read Pointer in Gray Code"| SYNC1
    SYNC1 -->|"Synchronized Read Pointer"| WP

    WP -->|"Write Pointer in Gray Code"| SYNC2
    SYNC2 -->|"Synchronized Write Pointer"| RP

    WP -->|"wfull"| FULL["FIFO Full"]
    RP -->|"rempty"| EMPTY["FIFO Empty"]
```



## Verification Environment

The verification environment is completely modular.

### Transaction

Stores all transaction information.

### Generator

Creates directed and randomized stimulus.

### Driver

Drives transactions onto the DUT interface.

### Monitor

Samples DUT signals and converts them into transactions.

### Scoreboard

Compares expected and actual results to verify correctness.

### Environment

Connects all verification components together.

---

## Verification Flow

```
Generator
    │
    ▼
 Driver
    │
    ▼
 Asynchronous FIFO DUT
    │
    ▼
 Monitor
    │
    ▼
 Scoreboard
```

---

## Simulation Results

The asynchronous FIFO was simulated using a SystemVerilog testbench. The EPWave waveform below shows the read and write operations, pointer updates, FIFO status signals, and data transfer.

### Simulation Waveform

<p align="center">
  <img src="./images/async_fifo_waveform.png" width="100%" alt="Asynchronous FIFO Simulation Waveform"/>
</p>

### Signals Observed

- `wclk` and `rclk` – Independent write and read clocks.
- `wdata` and `rdata` – Input and output data.
- `waddr` and `raddr` – Write and read addresses.
- `wptr_gray` and `rptr_gray` – Gray-coded pointers.
- `wfull` – FIFO full status.
- `rempty` – FIFO empty status.
- `winc` and `rinc` – Write and read control signals.


## Testcases Implemented

| Testcase | Description |
|----------|-------------|
| Write Only | Continuous write operations |
| Read Only | Continuous read operations |
| Write Read | Simultaneous read/write |
| Write Single | Single write transaction |
| Write Full | Verify FIFO full condition |
| Read Empty | Verify FIFO empty condition |
| Pointer Wrap Around | Pointer rollover verification |
| FIFO Reset | Reset functionality verification |
| Random Test | Randomized transactions |
| Alternate Write Read | Alternate write/read sequence |
| Write Faster Than Read | Different clock rate verification |

---

## Key Concepts Demonstrated

- Asynchronous FIFO Design
- Clock Domain Crossing (CDC)
- Gray Code Counters
- Binary to Gray Conversion
- Gray to Binary Synchronization
- Full and Empty Detection
- Pointer Wrap Around
- Two-Flip-Flop Synchronizer
- RTL Design
- Functional Verification
- Self-Checking Testbench
- Modular Verification Environment

---

## Tools Used

- SystemVerilog
- Verilog
- EDA Playground

---

## Applications

Asynchronous FIFOs are widely used in:

- Network Routers
- PCI Express
- USB Controllers
- Ethernet MAC
- DDR Memory Controllers
- DMA Engines
- Video Processing
- High-Speed Data Acquisition Systems
- SoC Designs
- FPGA and ASIC Designs

---

## Future Improvements

- Functional Coverage
- Assertions (SVA)
- Constrained Random Verification
- Code Coverage Analysis
- UVM-Based Verification Environment
- Regression Automation

---

## Author

**Tirth Bavaliya**

Electronics and Communication Engineering

RTL Design | ASIC Design | FPGA Design | Design Verification | VLSI

---

## License

This project is developed for educational purposes and interview preparation.
