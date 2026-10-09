## Strain Gauges Wiring Guide

### Key Notes
- **HX711** requires **3.3V power**, while **RP2040 Zero** uses **5V** → **Logic Level Converter** required.
- Connect **strain gauge/load cell** to HX711's **A+**, **A-**, **E+**, **E-** pins.
- Ensure strain gauge is compatible with HX711 (3.3V, 4-wire configuration).

***

### Pin-Out Mapping
| Strain Gauge Color | HX711 Pin | Description |
|--------------------|-----------|-------------|
| **Red**            | **E+**    | Excitation Positive |
| **Black**          | **E-**    | Excitation Negative (Ground) |
| **Yellow**         | **A-**    | Signal Negative |
| **White**          | **A+**    | Signal Positive |

<img width="371" height="331" alt="image" src="https://github.com/user-attachments/assets/8562a6d6-735a-4a81-b0e5-8128e98205d2" />


***

### Extended Wiring Chart 
#### _(Depending on your wire, the below is based on the wire from the amazon link provided in the hardware section)_
| Strain Gauge | Extended Cable | HX711 Pin |
|--------------|----------------|-----------|
| Black        | Black          | Red / E+  |
| Red          | Red            | Black / E-|
| Yellow       | Blue           | White / A-|
| White        | Green          | Green / A+|

<img width="623" height="331" alt="image" src="https://github.com/user-attachments/assets/0bf72ad3-6b9b-4be5-99ab-8891836fbcf0" />
