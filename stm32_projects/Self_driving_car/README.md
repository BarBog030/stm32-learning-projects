# Obstacle-avoiding car

## Goal

Drive a small four-wheel car and choose a free direction using three ultrasonic distance sensors.

## Hardware

- STM32 Nucleo-F446RE
- Three HC-SR04 ultrasonic sensors
- Four DC motors with a suitable dual-channel motor driver
- Battery and regulated supplies appropriate for the motors, sensors and MCU

## Pinout

| Function | STM32 pin | Peripheral |
| --- | --- | --- |
| Trigger | PA10 | TIM1_CH3 PWM |
| Middle sensor echo | PA8 | TIM1 input capture |
| Left sensor echo | PA0 | TIM2 input capture |
| Right sensor echo | PA6 | TIM3 input capture |
| Left motor direction | PC0, PC1 | GPIO |
| Right motor direction | PC2, PC3 | GPIO |
| Left motor speed | PB6 | TIM4_CH1 PWM |
| Right motor speed | PB7 | TIM4_CH2 PWM |
| Debug/programming | PA13 / PA14 | SWD |

The application mapping is visible in [`Core/Src/main.cpp`](./Core/Src/main.cpp). The project configuration is in [`Self_driving_car.ioc`](./Self_driving_car.ioc).

## Build and flash

Open the project in STM32CubeIDE, build with the STM32F4 GCC toolchain and flash through the Nucleo ST-LINK. Verify motor-driver wiring, sensor orientation and common ground before powering the motors.

## Technical decisions

Each HC-SR04 echo is measured using timer input capture. A periodic PWM trigger is generated for the sensors, while TIM4 PWM controls motor speed. A rule-based controller compares the three measured distances and turns toward the more open side.

## Limitations

This is a simple obstacle-avoidance demonstrator, not autonomous navigation. The controller is blocking and rule-based; there is no filtering, calibration workflow, closed-loop wheel feedback, collision recovery or formal safety handling. Sensor cross-talk and motor noise can affect behavior.

Video: [Obstacle-avoiding car demonstration](https://drive.google.com/file/d/1lz56aaBwP3h_9WMmjgezhz-f0q8OHLzU/view?usp=sharing)
