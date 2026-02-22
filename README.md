# STM32-microcontroller-led-blinking-
Basic STM32 Nucleo LED blinking project using GPIO configured in output mode. This project demonstrates microcontroller initialization, pin configuration, and delay-based LED toggling using Embedded C in STM32CubeIDE.
STM32 Nucleo LED Blink using CubeMX, STM32CubeIDE and Proteus

This project is a basic LED blinking program for the STM32 Nucleo board.
The code is first generated with the help of STM32CubeMX. After that the program is written and built in STM32CubeIDE.
The generated hex file is used for simulation in Proteus.
For real hardware implementation the code is directly uploaded to the STM32 board using STM32CubeIDE or Keil.

Software used
STM32CubeMX
STM32CubeIDE
Proteus
Keil uVision (optional)

Hardware used
STM32 Nucleo board
On board LED or external LED
USB cable

Step 1 – Creating the project using STM32CubeMX

Open STM32CubeMX and select your Nucleo board.
In the pinout section select the LED pin and set it as GPIO output.
Keep the clock configuration as default.
In project manager select the toolchain as STM32CubeIDE and give a project name.
Click on generate code.
After this the project will be created automatically.

Step 2 – Writing the program in STM32CubeIDE

Open the generated project in STM32CubeIDE.
Go to Core folder then open Src and select main.c file.
Inside the while(1) loop write the code to toggle the LED using HAL_GPIO_TogglePin and give some delay using HAL_Delay.
Build the project.
After building the hex file will be generated.

Step 3 – Simulation in Proteus using hex file

Open Proteus and select the same STM32 microcontroller.
Connect an LED to the same GPIO pin which was used in CubeMX.
Double click on the controller and load the generated hex file.
Run the simulation and the LED will start blinking.

Step 4 – Running on real hardware

Connect the STM32 Nucleo board to the PC using USB.
Click on run in STM32CubeIDE and the code will be flashed into the board.
The on board LED will start blinking.

If you are using Keil, open the project, build it and flash it using ST Link.

Result

The LED blinks with a fixed delay in both Proteus simulation and real hardware.

Learning outcome

This project helps in understanding GPIO configuration, code generation using CubeMX, building the project in STM32CubeIDE, generating hex file, simulation in Proteus and flashing the code into real hardware.

Author
Smrutiranjan Sahoo
