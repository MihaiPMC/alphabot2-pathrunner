# AlphaBot2 PathRunner

Arduino firmware for an AlphaBot2-Ar robot. It follows a line, detects junctions and checkpoints, and attempts a backup route if an infrared sensor detects an obstacle on the primary route.

## Hardware and setup

1. Use an AlphaBot2-Ar with its reflectance sensor array, infrared obstacle sensors, motor driver, joystick, NeoPixel LEDs, and SSD1306 OLED. The pin assignments are at the top of the sketch.
2. Install the `TRSensors` library from the AlphaBot2 Arduino examples and install `Adafruit GFX Library`, `Adafruit SSD1306`, and `Adafruit NeoPixel` via Arduino IDE's Library Manager.
3. Open `PathRunner/PathRunner.ino` in Arduino IDE, select the board and port for your kit, and upload the sketch.
4. Follow the display prompt to calibrate the reflectance sensors on your track. Check the thresholds and route definitions in the sketch before testing your own course.

The sketch keeps the route definitions, movement and sensor logic, and state machine in one file.
