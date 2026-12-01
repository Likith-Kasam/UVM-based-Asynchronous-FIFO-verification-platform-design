# UVM-Based Asynchronous FIFO Verification Platform

A learning project focused on understanding asynchronous FIFO design and building a reusable SystemVerilog UVM verification environment.

> **Project status:** This repository is being used for learning and hands-on exploration. The existing implementation is a reference starting point; modifications, additional tests, coverage, and simulation results will be documented as they are completed. Not every component in the repository is independently developed or fully verified by me.

## Learning Objectives

- Understand asynchronous FIFO operation across independent write and read clock domains.
- Study Gray-coded read/write pointers and pointer synchronization between clock domains.
- Understand FIFO full and empty generation.
- Explore how UVM agents generate, drive, and monitor read/write transactions.
- Study reference-model-based checking and scoreboard comparisons.
- Develop stronger verification through additional sequences, assertions, and functional coverage.

## Design Overview

The RTL contains an asynchronous FIFO with separate write and read control paths. The pointer logic uses Gray-code pointers and synchronization stages to transfer pointer information safely between clock domains.

The main RTL modules include:

| Module | Purpose |
|---|---|
| `async_fifo.v` | Top-level asynchronous FIFO |
| `wptr_full.v` | Write-pointer and full-condition logic |
| `rptr_empty.v` | Read-pointer and empty-condition logic |
| `gray_sync2d.v` | Synchronizes Gray-coded pointer information |
| `fifomem.v` | FIFO storage |

## UVM Verification Architecture

The testbench is organized around separate write and read agents.

- **Write agent:** write sequencer, driver, and monitor.
- **Read agent:** read sequencer, driver, and monitor.
- **Virtual sequencer:** coordinates activity across the read and write agents.
- **Reference model:** maintains expected FIFO data based on observed write transactions.
- **Scoreboard:** compares expected data against read transactions to check data integrity.
- **Sequences and tests:** provide stimulus for write/read activity and FIFO boundary conditions.

### Test Scenarios Present in the Source

The repository includes test classes intended to exercise scenarios such as:

1. Writing data and then reading it.
2. Filling the FIFO and exercising read/write activity around the full condition.
3. Filling and draining the FIFO to explore full and empty conditions.

Check the selected test in the testbench top before running: the top-level testbench currently selects `my_case0`. Other test classes should be selected explicitly if you want to run them.

## Repository Structure

```text
asynchronous_fifo/
├── RTL/
│   ├── async_fifo.v
│   ├── fifomem.v
│   ├── gray_sync2d.v
│   ├── rptr_empty.v
│   └── wptr_full.v
└── UVM/
    ├── agents, drivers, monitors, and sequencers
    ├── sequences and test cases
    ├── reference model and scoreboard
    └── testbench
```

## Current Scope and Future Work

This repository is a work in progress from a learning perspective. Planned areas to study, implement, and validate include:

- Run the existing testbench and record the simulator, compile/run commands, and results.
- Add directed tests for reset behavior, FIFO full/empty transitions, and simultaneous read/write operations.
- Add meaningful functional coverage for pointer and FIFO boundary scenarios.
- Add SystemVerilog Assertions for relevant FIFO protocol and pointer properties.
- Review and improve constrained-random stimulus and scoreboard checks.
- Document any bugs found, fixes made, and regression results.

Only features that have been implemented and simulated will be marked as completed.

The original project is acknowledged as the reference source. This repository is intended for educational use and further independent learning and development.
