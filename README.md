# STM32 LED Blink

Blink an LED from an STM32 GPIO pin. The project is generated in STM32CubeMX, built in STM32CubeIDE and simulated in Proteus.

<img src="images/proteus-circuit.jpeg" alt="Proteus circuit: LED between 3.3 V and pin PA5 of an STM32F103C6" width="420">

## Overview

| Item | Detail |
|---|---|
| Microcontroller in the simulation | STM32F103C6 |
| LED pin | PA5, GPIO output |
| LED wiring | 3.3 V to LED to PA5, so the LED is on when PA5 is low |
| Tools | STM32CubeMX, STM32CubeIDE, Proteus |

## Files

| Path | Contents |
|---|---|
| [firmware/stm32f103c6_led_blink.hex](firmware/stm32f103c6_led_blink.hex) | Built firmware |
| [simulation/stm32_led_blink.pdsprj](simulation/stm32_led_blink.pdsprj) | Proteus project |
| [images/](images) | Circuit picture |

The CubeIDE source project is not included in this repository.

## Run the simulation

1. Open the project from `simulation/` in Proteus.
2. Double-click the microcontroller. If the program file is not found, select the `.hex` from `firmware/`.
3. Start the simulation. The LED blinks.

## Build it yourself

1. In STM32CubeMX, select your microcontroller or board and set the LED pin as `GPIO_Output`.
2. Choose STM32CubeIDE as the toolchain and generate the code.
3. In `Core/Src/main.c`, add this inside `while (1)`:

```c
HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);
HAL_Delay(500);
```

4. Build the project. Enable hex output in the build settings if you need a `.hex` file.

## On real hardware

- Build for the exact chip on your board. The included `.hex` is for the STM32F103C6.
- Check which pin your board's LED uses. On many Nucleo-64 boards it is PA5.
- For an external LED, add a series resistor of about 330 ohm. The simulation circuit leaves it out.

## Author

**Smrutiranjan Sahoo**, Electronics and Communication Engineering
[GitHub](https://github.com/SMRUTIRANJAN30) · [Email](mailto:smrutiranjansahoopikun@gmail.com)
