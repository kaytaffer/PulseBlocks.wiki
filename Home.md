section 12 I/O ports: http://ww1.microchip.com/downloads/en/DeviceDoc/60001120F.pdf


PIC32 processor PIC32MX320F128H

switch 1: PORTD8, pin 2, INT1
switch 2: PORTD9, pin 7, INT2
switch 3: PORTD10, pin 8, INT3
switch 4: PORTD11, pin 35, INT4
button 1: PORTF1, pin 4 
button 2: PORTD5, pin 34
button 3: PORTD6, pin 36
button 4: PORTD7, pin 37

|switch|    port|pin| interrupt|
|------|--------|---|----------|
|    1 |   D(8) | 2 |     INT1 |
|    2 |   D(9) | 7 |     INT2 |
|    3 |   D(10)| 8 |     INT3 |
|    4 |   D(11)| 35|     INT4 |

|button|    port|pin| interrupt|
|------|--------|---|----------|
|    1 |   F(1) | 4 |     - |
|    2 |   D(5) | 34 |     - |
|    3 |   D(6) | 36 |     - |
|    4 |   D(7) | 37|     - |


42.2 [Manual_Oscillators_with_Enhanced_PLL](https://ww1.microchip.com/downloads/en/DeviceDoc/PIC32_Family_Reference_Manual_Oscillators_with_Enhanced_PLL.pdf)
OSCCON: Oscillator Control Register
This register controls clock switching and provides status information that allows current
clock source, PLL lock, and clock fail conditions to be monitored

[SPI manual](https://ww1.microchip.com/downloads/en/DeviceDoc/61106G.pdf)