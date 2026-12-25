# Joystick-Controlled Arduino Car

A small car that I drive with a joystick and that brakes by itself when an ultrasonic sensor sees an obstacle ahead.

![The car on its cardboard chassis, with the ultrasonic sensor at the front and the joystick beside it](images/joystick-car.jpg)

**When:** August 2025
**Type:** Personal project, Arduino and programming

## What it does

- Drives forward, back and turns based on joystick input
- Measures the distance ahead with an HC-SR04 ultrasonic sensor
- Stops the motors automatically when something gets too close, and lights a warning LED

## What I did

- Designed the circuit and assembled the chassis, motors, motor driver and sensors
- Wrote the control and collision-avoidance code in C/C++ for Arduino
- Tested it in different conditions and refined it through troubleshooting until it ran reliably

## Parts and tools

- Arduino Uno
- L298N-style dual motor driver
- 2 DC gear motors with wheels
- HC-SR04 ultrasonic distance sensor
- Analog joystick module
- Breadboard, LED and jumper wires
- Arduino IDE (C/C++)

## Skills shown

Circuit design, mechanical assembly, sensor integration, C/C++ programming, testing and troubleshooting.
