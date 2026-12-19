# Arduino Bidirectional Motor Control

## Project Overview

This project explores basic motor control using an Arduino microcontroller. The program generates digital output signals to control the direction of a motor through a repeating sequence of forward, stop, and reverse commands.

The project demonstrates how microcontrollers can automate physical systems using digital logic, timing functions, and programmed control sequences.

## Features

- Uses two digital output pins to control motor direction.
- Implements forward and reverse control signals.
- Includes stopping intervals between directional changes.
- Uses a timed sequence to automate motor commands.
- Continuously repeats the control cycle.

## How It Works

The Arduino uses two digital output pins to generate directional control signals:

- **Pin 8:** Forward control
- **Pin 12:** Reverse control

The program continuously executes the following sequence:

1. **Stop:** Both output pins are set to LOW.
2. **Forward:** Pin 8 is set to HIGH while Pin 12 remains LOW.
3. **Stop:** Both output pins return to LOW.
4. **Reverse:** Pin 12 is set to HIGH while Pin 8 remains LOW.

Each stage lasts 2 seconds before transitioning to the next state.

The sequence repeats automatically using Arduino's `loop()` function.

## Technical Concepts Demonstrated

- **Embedded Programming:** Developed using Arduino C++.
- **Digital Logic:** Applied HIGH and LOW signals to control digital outputs.
- **Microcontroller Programming:** Configured digital pins using `pinMode()`.
- **Timing Control:** Used `delay()` to regulate signal transitions.
- **Control Systems:** Implemented a repeating sequence of directional commands.
- **Program Structure:** Organized initialization and repeated operations using `setup()` and `loop()`.

## Technologies Used

- Arduino Microcontroller
- Arduino C++
- Digital Input/Output (I/O)
- Arduino IDE

## Hardware Considerations

The program is designed to provide directional control signals to a compatible motor driver.

Actual motor movement depends on the connected motor driver, motor, power supply, and wiring configuration.

A motor should not be connected directly to the Arduino's digital output pins.

## Project Images

### Arduino Motor Control Setup

![Arduino Fan Circuit](DC%20FAN.png)