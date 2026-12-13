# Tic-tac-toe on a 20x4 LCD

## Goal

Implement a two-player tic-tac-toe game on an HD44780-compatible 20x4 LCD controlled by a 4x4 membrane keypad.

## Hardware

- STM32 Nucleo-F446RE
- 20x4 character LCD with an HD44780-compatible controller
- 4x4 membrane keypad

## Pinout

LCD in 4-bit mode:

| LCD signal | STM32 pin |
| --- | --- |
| RS | PC0 |
| E | PC1 |
| D4 | PC2 |
| D5 | PC3 |
| D6 | PC4 |
| D7 | PC5 |

Keypad rows: PC6, PA6, PA7, PB6. Keypad columns: PA0, PA1, PA4, PB0. The full generated configuration is in [`TicTacToe_game.ioc`](./TicTacToe_game.ioc).

## Build and flash

Open the project in STM32CubeIDE, build with the STM32F4 GCC toolchain and flash through ST-LINK. Connect the LCD according to the pinout and provide the display's required supply and contrast circuit.

## Technical decisions

The LCD, keypad and game logic are separated into small C++ classes/modules. The game board is represented as a 3x3 logical board rendered with separators on the 20x4 display.

## Limitations

The game is a simple blocking bare-metal application without automated tests, debounce timing suitable for every keypad, persistent scores or configurable hardware mapping.

Video: [Tic-tac-toe demonstration](https://drive.google.com/file/d/1keBWqXqpR6E5W4ZIW0ICfqLp-XOboi68/view?usp=sharing)
