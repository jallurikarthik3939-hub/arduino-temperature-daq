# Arduino Temperature DAQ (0-100 C)

Heat and Mass Transfer lab project, Shiv Nadar University.

## My contribution
I handled the wiring, coding and testing.

## Goal
Build a low-cost data acquisition system that measures temperature from 0 to 100 C, and compare it with the lab's standard DAQ.

## Hardware
- Arduino Uno
- K-type thermocouple
- MAX6675 thermocouple amplifier (SPI, 12-bit)
- 0.96" I2C OLED display

Wiring: MAX6675 DO to pin 4, CS to pin 5, CLK to pin 6. OLED SDA to A4, SCL to A5.

## Method
The thermocouple was placed in room air, a warm water bath and hot water. At each point, readings from the Arduino DAQ and the lab DAQ (NI-DAQ / RTD indicator) were taken 3 times and averaged.

## Results
| Source | Arduino DAQ (C) | Lab DAQ (C) | Error |
|---|---|---|---|
| Room temperature | 26.8 | 25.0 | 7.2% |
| Warm water (~40 C) | 39.2 | 40.0 | 2.0% |
| Hot water (~60 C) | 62.2 | 60.0 | 3.7% |
| Very hot water (~80 C) | 81.4 | 80.0 | 1.75% |
| Near boiling water | 102.3 | 100.0 | 2.3% |

Error = |Arduino - lab| / lab x 100%. Errors were 1.75% to 3.7% from 40 C upward, and 7.2% at room temperature (the largest).

## Limitations
- Only 5 test points, each averaged over 3 readings.
- The lab DAQ was used as the reference; its calibration information was not supplied.
- Possible error sources: thermocouple nonlinearity, thermal lag in the water bath, cold-junction compensation.
