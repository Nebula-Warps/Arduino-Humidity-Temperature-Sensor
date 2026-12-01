# Arduino Humidity & Temperature Sensor (Tinkercad Simulation)

This project is a C++ program for an Arduino microcontroller that reads environmental data and displays it on an LCD screen. 

*Note: This project was built and tested using Tinkercad's 3D circuit simulator. The logic and wiring remain identical for the physical hardware version, which requires an Arduino board, a DHT11 sensor, a 16x2 LCD screen, and a power supply.*

## Tech Stack
*   **Language:** C++
*   **Hardware:** Arduino, DHT11 Sensor, 16x2 LCD Display
*   **Libraries:** `DHT.h`, `LiquidCrystal.h`

## How It Works
1.  **Setup:** Initializes the serial monitor, the DHT sensor on pin 2, and the LCD screen (pins 7-12).
2.  **Loop:** 
    *   Reads humidity using `HT.readHumidity()`.
    *   Reads temperature in Celsius using `HT.readTemperature()`.
    *   Prints the data to the LCD screen.
    *   Waits for 250ms and clears the screen to refresh the data.

## What I Learned
One of my easy projects. I learned how to wire a breadboard (virtually), how to use C++ libraries to interface with physical sensors, and how to output data to an LCD screen.
