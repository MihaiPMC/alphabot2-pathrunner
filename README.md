# AlphaBot2 PathRunner

Arduino firmware for an AlphaBot2-Ar robot. It follows a line, detects junctions and checkpoints, and attempts a backup route if an infrared sensor detects an obstacle on the primary route.

## Hardware and setup

1. Use an AlphaBot2-Ar with its reflectance sensor array, infrared obstacle sensors, motor driver, joystick, NeoPixel LEDs, and SSD1306 OLED. The pin assignments are at the top of the sketch.
2. Install the `TRSensors` library from the AlphaBot2 Arduino examples and install `Adafruit GFX Library`, `Adafruit SSD1306`, and `Adafruit NeoPixel` via Arduino IDE's Library Manager.
3. Open `PathRunner/PathRunner.ino` in Arduino IDE, select the board and port for your kit, and upload the sketch.
4. Position the robot on the track. Press the joystick when the display prompts you to calibrate the reflectance sensors. Press it again after calibration finishes to start.

## Route behavior

The robot follows the primary route between two checkpoints. When it detects an obstacle, it turns back to the last checkpoint and tries that segment’s backup route. If the backup route is also blocked, it stops and turns the LEDs red. Each track needs its own route definitions and sensor thresholds.

The sketch keeps the route definitions, movement and sensor logic, and state machine in one file.
