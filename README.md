# 🕹️ FPGA Multi-Game Arcade Console via VGA

![FPGA](https://img.shields.io/badge/Platform-Altera_Cyclone_II-blue.svg)
![Language](https://img.shields.io/badge/Language-Verilog_HDL-orange.svg)
![Board](https://img.shields.io/badge/Board-Terasic_DE2-green.svg)
![Status](https://img.shields.io/badge/Status-Completed-success.svg)

An impressive 7-in-1 retro arcade game console completely designed from scratch using **Verilog HDL** and synthesized on the **Altera DE2-115 FPGA** board. The system features a Master Finite State Machine (FSM), real-time VGA output, and hardware-debounced peripheral inputs.

---

## 📁 Demo & Full Documentation

* **🎥 Video Demo & 📄 Full Report:** [👉 Access Google Drive Here](https://drive.google.com/drive/folders/1o_8u_0yBG7w0hj5edY3h8tu_Xamy6tRX?usp=drive_link)

## ✨ Key Hardware Features

* **Zero-RAM On-the-fly Rendering:** 100% of the graphics are rendered using pure combinational logic (without any M9K Block RAM frame buffers), achieving absolute zero-latency and 60 FPS.
* **7 Independent Game Engines:** Includes *Pong, Snake, Space Invaders, Frogger, Flappy Bird, Dino, Breakout*.
* **Master FSM Control:** A robust Moore state machine that manages game states (Menu, Start, Countdown, Play, Pause, Game Over) and prevents race conditions during reset cycles.
* **Hardware Math Accelerators:** * Custom 10-bit **LFSR** (Linear Feedback Shift Register) for hardware pseudo-random number generation.
* **Double Dabble** (Shift-and-Add-3) algorithm for single-clock-cycle Binary to BCD conversion.
* **Debounced I/O:** Custom edge detectors and digital low-pass filters for mechanical push buttons and PS/2 keyboard protocols.

## 🛠️ Hardware Requirements

* **FPGA Board:** Terasic DE2 (Altera Cyclone II `EP2C35F672C6`)
* **Display:** Monitor with VGA Analog Input (640x480 @ 60Hz supported)
* **Input:** PS/2 Keyboard & On-board Push Buttons/Switches

## 📂 Project Structure

The repository is structured following a strict Top-Down design methodology:

```text
📦 FPGA-VGA-Game-Console
 ┣ 📂 Core & FSM              # Master state machine, Binary-to-BCD, Text renderers
 ┣ 📂 Game Engines            # Logic (Sequential) and Display (Combinational) for 7 games
 ┣ 📂 Hardware & Interface    # VGA Controller, Clock Divider, PS/2 Keyboard, Debouncers
 ┣ 📜 Game_Console_Top.v      # Top-level module with RGB Multiplexer
 ┗ 📜 Project.qpf             # Quartus II Project File
```

## 🚀 How to Run

1. Clone this repository to your local machine.
2. Open `Project.qpf` using **Altera Quartus II** (v13.0sp1 or later recommended).
3. Ensure the Pin Assignments match the DE2 board specification.
4. Compile the project completely (`Ctrl + L`).
5. Program the generated `.sof` file onto the FPGA using the USB-Blaster.
6. Connect a VGA monitor and a PS/2 keyboard to start playing!

## 📊 Resource Utilization

The architecture is highly optimized, demonstrating efficient logic sharing and hardware multiplexing without memory overhead:

* **Logic Elements (LEs):** 15,454 / 114,480 (13.5%)
* **Total Registers:** 2,378 (2%)
* **Embedded Memory (M9K):** **0 bits (0%)**
* **Max Frequency (Fmax):** 58.46 MHz (Safely covers the 25.175 MHz VGA Pixel Clock timing constraint)

## 👥 Authors

* **Nguyễn Đình Nhật Nguyên**
* **Trịnh Long Nhật**

*Developed as the final project for the Digital System Design with HDL course.*
