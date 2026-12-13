# STM32 hardware projects

Three STM32F446RE projects built on a Nucleo-F446RE board using STM32 HAL and C++.

## Projects

- [Bluetooth servo](./Bluetooth_servo/README.md) — HC-05 UART control of an SG90 servo using PWM.
- [Tic-tac-toe](./TicTacToe_game/README.md) — a 20x4 HD44780 LCD and 4x4 membrane keypad game.
- [Obstacle-avoiding car](./Self_driving_car/README.md) — three HC-SR04 sensors and four DC motors.

Each project contains its STM32CubeMX `.ioc` file, CubeIDE project files, application source and the required CMSIS/HAL sources. Generated build output is excluded from Git.

## Learning context

These projects were created as personal exercises while following the general topics from the [Embedded Software Development using C/C++ course on Udemy](https://www.udemy.com/course/embedded-software-development-using-cpp/?couponCode=25BBPMXINACTIVE). The application code is my own learning work.

The application code is licensed under the repository MIT license. STMicroelectronics files retain their original license notices in each project's `Drivers/` directory.
