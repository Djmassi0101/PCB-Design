# PCB-Design
ELECTRONIC DICE – MICROCONTROLLER I/O EXPLANATION
====================================================


WHAT THE ARDUINO DOES
----------------------
The Arduino acts as the brain of the electronic dice. It waits for a button
press, generates a random number from 1 to 6, and lights up the correct LEDs
to show that number as a dice face.


INPUTS TO THE ARDUINO
----------------------
Push Button (1 digital input pin):
The button is wired between a digital input pin and ground. When not pressed,
the pin reads HIGH (held up by the Arduino's internal pull-up resistor). When
pressed, it gets pulled to ground and reads LOW. The Arduino detects this LOW
signal as a button press event.


OUTPUTS FROM THE ARDUINO
-------------------------
LED Control (7 digital output pins):
A standard dice face uses up to 7 LED positions arranged in a grid. Each LED
position is driven by one output pin through a current-limiting resistor. The
Arduino sets the relevant pins HIGH to turn LEDs on and LOW to turn them off.

The 7 positions map to each dice face like this:

  Dice Face 1 -> Center only
  Dice Face 2 -> Top-right, Bottom-left
  Dice Face 3 -> Top-right, Center, Bottom-left
  Dice Face 4 -> All 4 corners
  Dice Face 5 -> All 4 corners + Center
  Dice Face 6 -> All 4 corners + Left-middle + Right-middle


HOW IT WORKS (STEP BY STEP)
-----------------------------
1. Arduino powers on and sets all LED pins LOW (all off)
2. It continuously watches the button input pin
3. When a button press is detected (pin goes LOW), it triggers a random number routine
4. The Arduino picks a number between 1 and 6 using a random seed
5. It looks up which LED positions correspond to that number
6. It sets those output pins HIGH, lighting the correct LEDs
7. After a short display time, it resets and waits for the next press


RESISTOR CALCULATION
---------------------
Formula: R = (Vcc - Vf) / I

  R = (5V - 2V) / 0.015A
  R = 3V / 0.015A
  R = 200 Ohms

Each LED gets a 200 Ohm resistor in series to safely limit current to 15mA.
