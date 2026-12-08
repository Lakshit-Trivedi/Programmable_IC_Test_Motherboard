# Programmable IC Test Motherboard

A full-stack hardware/software control platform built on an Intel/Altera Cyclone IV FPGA (DE0-Nano) for automated mixed-signal IC characterization and digital scan-chain testing. 

This repository contains the Verilog RTL modules, Platform Designer (Qsys) system configuration, Nios II embedded C firmware, JTAG TCL communication bridge and standalone PySide6 desktop GUI.

## Key Capabilities
- **Programmable Power & Bias Control:** Configures 8 independent LDO channels supporting Supply Voltage ($0.808\text{ V} - 4.0\text{ V}$) and Bias Voltage ($0\text{ V} - 0.8\text{ V}$) modes via SPST analog switch routing.
- **Programmable Current References:** Controls 4 precision current reference channels ($1\text{ }\mu\text{A} - 300\text{ }\mu\text{A}$) with automatic RDAC quantization calculation and back-calculation verification.
- **4-Chip AD5263 SPI Controller:** Custom Verilog SPI master (`4x4` channels) with automated dual-write sequences and SDO hardware verification masks.
- **Configurable Scan Chain Engine:** Generates variable-length serial scan patterns (up to 2048 bits) with programmable clock division ($50\text{ MHz} / n$) and optional DUT `Dout` readback bit-comparison.
- **Standalone Desktop Host & Flash Boot:** Boots both FPGA logic and Nios II firmware directly from onboard EPCS64 flash, communicating with a standalone Windows GUI over JTAG UART (`system-console`) without requiring an active IDE session.

## Repository Architecture
- `/rtl` — Custom Verilog HDL modules (top-level wrapper, AD5263 SPI master, scan chain controller).
- `/firmware` — Nios II embedded C application (`main.c`) for JSON payload parsing, Avalon-MM register control, and hardware readback reporting.
- `/software` — PySide6 desktop GUI (`UniversalTestBoard_GUI.py`), JTAG TCL bridge (`jtag_comm.tcl`), and PyInstaller packaging scripts.
