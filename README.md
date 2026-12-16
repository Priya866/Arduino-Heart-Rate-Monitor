# Arduino-Based Heart Rate Monitoring System

## Project Overview
This is an educational heart-rate monitoring simulation developed using Arduino Uno and Wokwi.

The project generates virtual pulse signals, calculates simulated Beats Per Minute (BPM), and displays the result on a 16×2 I2C LCD.

## Components Used
- Arduino Uno
- Potentiometer (virtual sensor input)
- Red LED
- 220Ω resistor
- 16×2 I2C LCD
- Half breadboard

## Software Used
- Wokwi Simulator
- Arduino C/C++

## Working Principle
1. Arduino generates a virtual pulse signal.
2. It detects simulated heartbeat pulses.
3. It calculates BPM using the time interval between pulses.
4. The LCD displays the calculated BPM.
5. The LED acts as an indicator.

## Project Output
Example simulated reading: 72 BPM.

## Important Note
This is a software-based educational simulation. It does not measure an actual person's heartbeat.

## Future Improvements
- Integrate a physical pulse sensor.
- Add abnormal reading alerts.
- Develop a real-time heart-rate monitoring prototype.

## Wokwi Simulation
[Click here to view my project](https://wokwi.com/projects/483478831833992193)
