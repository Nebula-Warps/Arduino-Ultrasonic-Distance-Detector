# Arduino Ultrasonic Distance Detector (Upgraded Non-Blocking Version)

An upgraded C++ program for a portable Arduino microcontroller that measures distance using an HC-SR04 ultrasonic sensor and displays the results on a 16x2 LCD screen.

## V2 Upgrades (Embedded Systems Best Practices)
*   **Non-Blocking Architecture:** Replaced blocking `delay()` calls with `millis()` and `micros()` timers so the system stays responsive.
*   **Button Debouncing:** Implemented a software debounce filter (`buttonStableUs`) to ensure clean single-press trigger readings.
*   **State Management:** Tracks states (`pressPending`, `hasPinged`, `showingResult`) to prevent overlapping sensor pings.
*   **Animated UI:** Displays "Place a target / waiting..." with an animated dot cycle on the LCD while idle.
*   **No-Echo Handling:** Detects timeout (`echoUs == 0`) and safely prints "No echo" instead of hanging.

## Tech Stack
*   **Language:** C++ (Arduino)
*   **Hardware:** Arduino, HC-SR04 Ultrasonic Sensor, Push Button, 16x2 LCD
*   **Libraries:** `LiquidCrystal.h`, `Arduino.h`

## Physics & Math
*   `pulseIn()` measures the echo time in microseconds.
*   Distance in cm: `echoUs * 0.01715f` (based on speed of sound and round-trip / 2).
*   Converts cm to inches (`ptcm / 2.54f`) and miles (`ptcm / 160934.4f`).

## What I Learned
This version taught me how real embedded engineers write firmware: never block the CPU. By using timing loops and state flags, I made the circuit responsive, debounced, and robust against sensor timeouts.
