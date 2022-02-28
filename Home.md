section 12 I/O ports: http://ww1.microchip.com/downloads/en/DeviceDoc/60001120F.pdf

PIC32 processor PIC32MX320F128H

42.2 [Manual_Oscillators_with_Enhanced_PLL](https://ww1.microchip.com/downloads/en/DeviceDoc/PIC32_Family_Reference_Manual_Oscillators_with_Enhanced_PLL.pdf)
OSCCON: Oscillator Control Register
This register controls clock switching and provides status information that allows current
clock source, PLL lock, and clock fail conditions to be monitored

[SPI manual](https://ww1.microchip.com/downloads/en/DeviceDoc/61106G.pdf)

# switches & buttons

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

# interrupts
| interrupt | flag     | enable   | priority    | subpriority |
| --------- | -------- | -------- | ----------- | ----------- |
| INT1      | IFS0<7>  | IECO<7>  | IPC1<28:26> | IPC1<25:24> |
| INT2      | IFS0<11> | IECO<11> | IPC2<28:26> | IPC2<25:24> |
| INT3      | IFS0<15> | IECO<15> | IPC3<28:26> | IPC3<25:24> |
| INT4      | IFS0<19> | IECO<19> | IPC4<28:26> | IPC4<25:24> |
| Timer2    | IFS0<8>  | IECO<8>  | IPC2<4:2>   | IPC2<1:0>   |         