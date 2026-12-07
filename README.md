# MCT423-dual-arduino-control

# Multi-Switch Truth Table Control & Dual-Arduino UART Communication

This repository contains the Arduino sketches and circuit documentation for a 4-input, 4-output truth-table-driven control system implemented across two architectures:

1. **Single-Arduino Implementation (Wokwi):** Direct GPIO input polling using internal pull-up resistors (`INPUT_PULLUP`) and 4-bit LED output control on a single Arduino Uno.
2. **Dual-Arduino Serial UART Implementation (Proteus 8):** Distributed two-microcontroller architecture where a **Transmitter Arduino (`ARD1`)** reads four pushbuttons and sends single-character commands over `TX`/`RX` (`9600 bps`) to a **Receiver Arduino (`ARD2`)**, which decodes the commands and drives four LEDs.


How to Run
Wokwi (Single Arduino)
Open the Wokwi Arduino Uno project and paste the contents of single_arduino_control.ino into sketch.ino.

Verify all four LED cathodes connect to GND and each switch bridges its assigned pin (6–9) to GND.

Click Save and press Play to test each button.

Proteus 8 Professional (Dual Arduino)
Open transmitter_switches.ino in the Arduino IDE, select Arduino Uno, and click Sketch 
→
→ Export Compiled Binary (Ctrl + Alt + S) to generate its .hex file.

Repeat the export step in a separate folder for receiver_leds.ino to generate the second .hex file.

In Proteus ISIS, double-click ARD1 and attach the transmitter .hex file under Program File; double-click ARD2 and attach the receiver .hex file.

Ensure both the switch side and LED side share a GROUND terminal, then click Run Simulation.
