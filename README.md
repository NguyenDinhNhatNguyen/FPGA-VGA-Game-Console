# 🕹️ FPGA Multi-Game Arcade Console via VGA

![FPGA](https://img.shields.io/badge/Platform-Altera_Cyclone_IV-blue.svg)
![Language](https://img.shields.io/badge/Language-Verilog_HDL-orange.svg)
![Board](https://img.shields.io/badge/Board-Terasic_DE2--115-green.svg)
![Status](https://img.shields.io/badge/Status-Completed-success.svg)

An 8-in-1 retro arcade game console completely designed from scratch using **Verilog HDL** and synthesized on the **Altera DE2-115 FPGA** board. The system features a Master Finite State Machine (FSM), real-time VGA output, and hardware-debounced peripheral inputs.

---

## ✨ Key Hardware Features

* **Zero-RAM On-the-fly Rendering:** 100% of the graphics are rendered using pure combinational logic (without any M9K Block RAM frame buffers), achieving absolute zero-latency and 60 FPS.
* **8 Independent Game Engines:** Includes *Pong, Snake, Space Invaders, Frogger, Flappy Bird, Dino, Breakout, and TicTacToe*.
* **Master FSM Control:** A robust Moore state machine that manages game states (Menu, Start, Countdown, Play, Pause, Game Over) and prevents race conditions during reset cycles.
* **Hardware Math Accelerators:** * Custom 10-bit **LFSR** (Linear Feedback Shift Register) for hardware pseudo-random number generation.
    * **Double Dabble** (Shift-and-Add-3) algorithm for single-clock-cycle Binary to BCD conversion.
* **Debounced I/O:** Custom edge detectors and digital low-pass filters for mechanical push buttons and PS/2 keyboard protocols.

## 🛠️ Hardware Requirements

* **FPGA Board:** Terasic DE2-115 (Altera Cyclone IV E `EP4CE115F29C7N`)
* **Display:** Monitor with VGA Analog Input (640x480 @ 60Hz supported)
* **Input:** PS/2 Keyboard & On-board Push Buttons/Switches

## 📂 Project Structure

The repository is structured following a strict Top-Down design methodology:

```text
📦 FPGA-VGA-Game-Console
 ┣ 📂 Core & FSM              # Master state machine, Binary-to-BCD, Text renderers
 ┣ 📂 Game Engines            # Logic (Sequential) and Display (Combinational) for 8 games
 ┣ 📂 Hardware & Interface    # VGA Controller, Clock Divider, PS/2 Keyboard, Debouncers
 ┣ 📜 Game_Console_Top.v      # Top-level module with RGB Multiplexer
 ┗ 📜 Project.qpf             # Quartus II Project File
