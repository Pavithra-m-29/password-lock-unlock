# Arduino 4x4 Matrix Keypad Password Security System

## Project Overview
This project demonstrates a digital code authentication lock framework implemented using an **Arduino Uno** connected to a flexible **4x4 Matrix Membrane Keypad Module**. The embedded control logic reads matrix hex row/column intersections to parse manual keystrokes, compares input values against a predefined 4-digit master password array (`"1234"`), and outputs the verification log status dynamically on the serial communication layer.

---

## Components Used
* **Arduino Uno** (Microcontroller Platform)
* **4x4 Membrane Matrix Keypad** (16-Key Input Interface)
* **Laptop / PC** (For data monitoring and debug console logs)
* **Solid Core Hookup Jumper Cables**

---

## Circuit Configuration
The 8 pins trailing from the membrane ribbon cable represent the 4 Rows and 4 Columns of the matrix keypad grid. These lines are mapped sequentially to the digital inputs of the Arduino Uno:

| Keypad Matrix Pins | Arduino Uno Pin | Description |
|--------------------|-----------------|-------------|
| **Row 1 (R1)** | Digital Pin / GPIO | Grid Row 1 Control Line |
| **Row 2 (R2)** | Digital Pin / GPIO | Grid Row 2 Control Line |
| **Row 3 (R3)** | Digital Pin / GPIO | Grid Row 3 Control Line |
| **Row 4 (R4)** | Digital Pin / GPIO | Grid Row 4 Control Line |
| **Col 1 (C1)** | Digital Pin / GPIO | Grid Column 1 Control Line |
| **Col 2 (C2)** | Digital Pin / GPIO | Grid Column 2 Control Line |
| **Col 3 (C3)** | Digital Pin / GPIO | Grid Column 3 Control Line |
| **Col 4 (C4)** | Digital Pin / GPIO | Grid Column 4 Control Line |

---

## Core Operational Features
* **Matrix Scanning Logic:** Scans intersecting row and column lines to dynamically register inputs without dedicating 16 individual digital pins to the microcontroller.
* **Encrypted Serial Feedback:** Standard keystroke entry actions echo masked string assets (`****`) on screen to uphold baseline privacy interface expectations.
* **Security Lock Logic:** Automatically triggers an explicit `LOCKED` notification loop on the terminal interface if input data sequences fail to match the internal structural master key.

---

## Software Framework Requirements
* **Arduino IDE** (Standard compiler environment platform)
* **Keypad Library** (Custom library by Mark Stanley and Alexander Brevig for managing matrix pin state patterns)

---

## How to Set Up and Run
1. Wire up the 8-pin keypad ribbon connector header pins directly into your assigned digital GPIO lines on the Arduino Uno board.
2. Launch the **Arduino IDE** space and ensure you have installed the **Keypad** library through the Library Manager.
3. Open the main control script program and ensure your pin mapping arrays (`rowPins` and `colPins`) correspond directly with your physical board wiring channels.
4. Set your compiler parameters via **Tools -> Board -> Arduino Uno** and select your active system COM port interface.
5. Upload the compiled firmware binary directly onto the controller board hardware.
6. Open your **Serial Monitor** interface panel, set the telemetry baud rate to `9600`, and type in your security string sequences via the membrane keypad to test access authorizations!

---

## System Hardware Preview
Below is the system layout and terminal logging execution snapshot captured during live testing:

<img width="1200" height="1600" alt="WhatsApp Image 2026-07-02 at 1 16 18 PM (1)" src="https://github.com/user-attachments/assets/0aec88fd-6707-4a4d-9540-047b0c3242e7" />

---

## Author
Pavithra M
