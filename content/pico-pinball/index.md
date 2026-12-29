---
title: "Pico-Pinball Project"
date: 2026-12-25
description: "Laser cutting, electronics, 3D modeling and printing my pinball arena."
draft: false
---

## Project Overview

For this project, I wanted to make a small pinball game with two buttons controlling two servo-powered flippers. I also wanted to give my arena a cute theme, so I chose a star, a crescent moon and a cloud for the obstacles. The aim was to combine laser cutting, electronics, coding and 3D printing in one project.

## Laser Cutting

I started with the wooden structure of the pinball arena. The pieces were cut using an xTool laser cutter. The design included slots for assembling the walls, cross-shaped openings for attaching the 3D-printed obstacles, and openings for the buttons and servo motors.

![Laser cutting the plywood pieces](laser-cutting-1.webp)

![Cutting the slots and button openings](laser-cutting-2.webp)

After cutting, I assembled the pieces into the sloped arena. The cross-shaped openings allow the obstacles to be placed in different positions.

## Electronics and Servo Motors

The electronic setup includes:

- Raspberry Pi Pico
- Two servo motors
- Two push buttons
- Mini breadboard
- Jumper wires

The two servo motors are mounted near the bottom of the arena, and the two buttons are attached to the front panel. The wiring is underneath the playing surface.

![Wiring and components underneath the arena](electronics.webp)

I tested the servo movement before adding the 3D-printed flippers. This was an early motor test, rather than a test of the completed pinball game.

[Watch my early servo motor test (video)](servo-test.mp4)

## Programming in Thonny

I used MicroPython in Thonny to control the motors with the Raspberry Pi Pico. Each servo has its own PWM pin and each button has its own input pin.

| Component | GPIO pin |
| --- | --- |
| Servo 1 | GP0 |
| Servo 2 | GP1 |
| Button 1 | GP21 |
| Button 2 | GP10 |

Both servos use a PWM frequency of 50 Hz. The buttons use internal pull-up resistors, so a pressed button is read as 0. The function `dondur()` sends one of two PWM signals for 0.5 seconds, then stops the signal. The direction/state variable changes after each button press. The code also waits for the button to be released, so holding it down does not repeatedly activate the motor.

Here is the version of the code I have from this stage of the project:

```python
from machine import Pin, PWM
import time

servo1 = PWM(Pin(0))
servo1.freq(50)
servo2 = PWM(Pin(1))
servo2.freq(50)

button1 = Pin(21, Pin.IN, Pin.PULL_UP)
button2 = Pin(10, Pin.IN, Pin.PULL_UP)

SURE1 = 0.5
SURE2 = 0.5

def dondur(servo, ileri, sure):
    if ileri:
        servo.duty_u16(3277)
    else:
        servo.duty_u16(6554)
    time.sleep(sure)
    servo.duty_u16(0)

yon1 = True
yon2 = True

while True:
    if button1.value() == 0:
        dondur(servo1, yon1, SURE1)
        yon1 = not yon1
        while button1.value() == 0:
            time.sleep(0.01)
    if button2.value() == 0:
        dondur(servo2, yon2, SURE2)
        yon2 = not yon2
        while button2.value() == 0:
            time.sleep(0.01)
    time.sleep(0.02)
```

<!-- Add the original Thonny screenshot here if available. Confirm this is the final uploaded code before the final submission. -->

## Measuring the Arena

Before preparing the 3D models, I measured the openings and the servo horn to make sure the parts would fit the existing arena.

| Measurement | Size |
| --- | ---: |
| Cross-shaped opening (overall) | 10.2 mm |
| Width of each cross arm | 3.3 mm |
| Horizontal gap between neighboring openings | 19.4 mm |
| Vertical gap between neighboring openings | 14.5 mm |
| Ball diameter | 15 mm |
| Servo horn length | 36 mm |
| Servo horn height | 5 mm |

The horizontal center-to-center spacing is 29.6 mm (19.4 + 10.2), while the vertical center-to-center spacing is 24.7 mm (14.5 + 10.2).

![The assembled arena with both servos and buttons, before installing the printed parts](arena-setup.webp)

## 3D Modeling in Fusion

I chose three simple obstacle shapes and two flippers. I used CAD assistance to prepare the models from my measurements and checked the parts in Autodesk Fusion.

- **Star:** A small obstacle with one cross-shaped mounting peg.
- **Crescent moon:** A curved obstacle with one cross-shaped mounting peg.
- **Cloud:** A wider obstacle with two mounting pegs, designed to span two neighboring openings.
- **Left and right flippers:** Two mirrored parts with a slot designed to fit over the servo horn.

I needed at least one part that attaches to a single cross opening and another part that spans at least two openings. The star and moon meet the first design requirement, while the cloud is intended to meet the second. This will be confirmed once the parts are fitted to the board.

The mounting pegs were designed at 9.9 mm overall and 3.0 mm arm width, leaving 0.3 mm total clearance compared with the openings. This small difference is intended to make the parts easier to insert.

During the modeling process, I noticed an issue with the scale of an imported sketch and also checked the curved edges in Fusion. The models were revised before preparing the final files for printing.

<!-- Add Fusion screenshots of the five models and a view showing the mounting pegs here. -->

## 3D Printing

I sent the five pieces to a Bambu Lab 3D printer and chose pink filament for the arena theme. In the photo, the print is at 35%, and the printer screen shows a nozzle temperature of 220°C and bed temperature of 55°C.

![The five pink parts being 3D printed](3d-printing.webp)

The printing process is still in progress at this stage of my documentation.

## Final Assembly and Testing

Once the printing is complete, my next steps are to:

- Check that the single and double mounting pegs fit into the cross-shaped openings.
- Install the flippers on the servo horns and check their movement.
- Test both buttons and observe the flippers' response.
- Test the pinball with the 15 mm ball and check whether it can move around the obstacles.

<!-- Replace this section with the actual results and add photographs of the assembled game and a final gameplay video once testing is complete. -->

## Reflection

One of the main things I learned from this project was how important measurements are when combining different fabrication methods. The shape of an obstacle is not enough by itself; it also has to fit into the laser-cut board. The small clearance in the mounting pegs and the dimensions of the servo horn both affect how well the final pieces will work. My next step is to check these design decisions on the actual printed parts.

## Final Assembly

After 3D printing my designs, I attached the two flippers to the servo motors and mounted the cloud, star, and crescent-shaped obstacles on the arena. I chose red filament to create a consistent visual design.

![Final assembly](final-pinball-1.webp)

![Completed Pico-Pinball](final-pinball-2.webp)

## Design Files

The STL files used to 3D print the obstacles and flippers for my Pico-Pinball project are available below.

- [Cloud](Bulut_Smooth.stl)
- [Crescent](Hilal_Smooth.stl)
- [Star](Yildiz_Smooth.stl)
- [Left Flipper](Sol_Flipper_Smooth.stl)
- [Right Flipper](Sag_Flipper_Smooth.stl)
