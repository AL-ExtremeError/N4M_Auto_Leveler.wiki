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

<img width="1090" height="903" alt="image" src="https://github.com/user-attachments/assets/7b007aa6-63ce-4cc6-94fd-c63134e1ee97" />


***

### Extended Wiring Chart 
#### _(Depending on your wire, the below is based on the wire from the amazon link provided in the hardware section)_
| Strain Gauge | Extended Cable | HX711 Pin |
|--------------|----------------|-----------|
| Red          | Red            | RED / E+  |
| Black        | Black          | BLK / E-|
| Yellow       | Blue           | WHT / A-|
| White        | Green          | GRN / A+|

<img width="623" height="331" alt="image" src="https://github.com/user-attachments/assets/0bf72ad3-6b9b-4be5-99ab-8891836fbcf0" />


***

### Final Result

<img width="1112" height="410" alt="image" src="https://github.com/user-attachments/assets/0ccf95c6-2a9c-49b9-8ba5-91e438239c0e" />
