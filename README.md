# FPGA VGA Game Console

Course project for Digital System Design with HDL (CE213), University of Information Technology (UIT), VNU-HCM. Seven small arcade games written in Verilog for the Terasic DE2 board (Cyclone II EP2C35F672C6), shown on a VGA monitor at 640 x 480, 60 Hz, and played with the board's push buttons or a PS/2 keyboard.

Video demo and full report: [Google Drive](https://drive.google.com/drive/folders/1o_8u_0yBG7w0hj5edY3h8tu_Xamy6tRX?usp=drive_link)

## Games

Pong, Snake, Space Invaders, Frogger, Flappy Bird, Dino and Breakout. Each game has a logic module (positions, collisions, score, updated by clocked logic) and a display module that decides the colour of each pixel from the current VGA x, y position. There is no frame buffer: the picture is computed pixel by pixel while the screen is being drawn.

## How it is organised

- `Game_Logic_Master.v`: a state machine shared by all games with the states menu, start message, countdown, play, pause, round win and result.
- `VGA_Controller.v`: 640 x 480 timing from a 25 MHz pixel clock (`Clock_Divider.v` halves the 50 MHz board clock).
- `ps2_keyboard.v`, `Input_Handler.v`, `Button_Debouncer.v`: keyboard decoding and debounced push buttons.
- Pong, Frogger, Space Invaders and Flappy Bird use a 10-bit LFSR for random values.
- `Bin2BCD.v` splits the 8-bit score into tens and ones (with `/` and `%`) for the two 7-segment displays HEX1 and HEX0.
- `Game_Console_Top.v` connects everything and selects which game's pixel colour goes to the VGA output.

```
Core & FSM/              state machine, menu, text and number rendering, Bin2BCD
Game Engines/            *_logic.v and *_display.v for each game
Hardware & Interface/    VGA timing, clock divider, PS/2, debouncers, 7-segment
Game_Console_Top.v       top level
Project.qpf / .qsf       Quartus project with DE2 pin assignments
```

## Controls

| Input | Function |
|-------|----------|
| SW[2:0] | choose the game |
| SW[4] | 1 = PS/2 keyboard, 0 = board push buttons |
| SW[5] | two-player mode (Pong) |
| SW[6] | pause |
| SW[15] | reset |
| SW[16] | back to the menu |
| SW[17] | start |
| KEY[3:0] | game buttons |

## Synthesis results

Numbers from the course presentation (Quartus II, EP2C35F672C6):

| Item | Value |
|------|-------|
| Logic elements | 10,708 / 33,216 (about 32%) |
| Registers | 2,238 |
| I/O pins | 75 |
| Memory bits | 0 |
| Fmax | 58.46 MHz (design runs at 25 MHz) |

## Building

1. Open `Project.qpf` in Quartus II 13.0 SP1.
2. Compile, then program the `.sof` onto the DE2 with the USB-Blaster.
3. Connect a VGA monitor and, if you want, a PS/2 keyboard.

## Authors

Nguyễn Đình Nhật Nguyên and Trịnh Long Nhật
