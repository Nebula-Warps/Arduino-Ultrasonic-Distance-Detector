# Arduino Ultrasonic Distance Detector (Tinkercad Simulation)

This project is a C++ program for an Arduino microcontroller that measures distance using an ultrasonic sensor (HC-SR04) and displays the results on a 16x2 LCD screen. 

*Note: This project was built and tested using Tinkercad's circuit simulator. The logic, physics calculations, and wiring remain identical for the physical hardware version.*

## Tech Stack
*   **Language:** C++
*   **Hardware:** Arduino, HC-SR04 Ultrasonic Sensor, 16x2 LCD Display
*   **Libraries:** `LiquidCrystal.h`

## How It Works (The Physics)
1.  **Trigger:** The Arduino sends a 10-microsecond HIGH pulse to the `trig` pin.
2.  **Echo:** The sensor emits an ultrasonic wave and listens for the echo.
3.  **Time-of-Flight:** `pulseIn()` measures the time (in microseconds) it takes for the sound wave to bounce back.
4.  **Calculation:** Since sound travels at ~343 m/s (34,300 cm/s), the code calculates distance:
    *   `Distance (cm) = (Time * 0.000001 * 34300) / 2` (divided by 2 because the sound travels there and back).
5.  **Display:** The calculated distance is printed to the Serial Monitor and the LCD screen.

## What I Learned
This project taught me how to interface with physical sensors using C++. I learned how to use timers (`delayMicroseconds`), how to read digital pulses, and how to translate real-world physics (speed of sound) into mathematical formulas in code.
