# Bluetooth-controlled servo

## Goal

Control an SG90 servo from a phone or another Bluetooth serial device through an HC-05 module.

## Hardware

- STM32 Nucleo-F446RE
- HC-05 Bluetooth UART module
- SG90 servo
- Separate, suitable 5 V supply for the servo when required by the setup

## Pinout

| Function | STM32 pin | Peripheral |
| --- | --- | --- |
| HC-05 RX data received by STM32 | PA10 | USART1_RX |
| HC-05 TX (optional return path) | PA9 | USART1_TX |
| Servo signal | PB8 | TIM4_CH3 PWM |
| Debug/programming | PA13 / PA14 | SWD |

The CubeMX configuration is in [`Bluetooth_servo.ioc`](./Bluetooth_servo.ioc). The application accepts `L`, `M` and `R` commands for left, middle and right positions.

## Build and flash

Open the project directory in STM32CubeIDE, select the STM32F4 GCC toolchain, build and flash through the Nucleo ST-LINK. Pair the HC-05 and send `L`, `M` or `R` at 9600 baud.

## Technical decisions

The servo uses timer PWM, while the HC-05 is read through a small C++ UART wrapper. GPIO and peripheral setup is kept explicit in the application to make the hardware mapping visible while learning the HAL.

## Limitations

UART reception is blocking, only three positions are supported, and HAL return values are not handled comprehensively. Servo power and common ground must be wired correctly.

Video: [Bluetooth servo demonstration](https://drive.google.com/file/d/1ejPJAnKRrEV4hJyGKOiMhJ0156-G11pH/view?usp=sharing)
