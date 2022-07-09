Servo:
- [MG996R datasheet](https://www.electronicoscaldas.com/datasheet/MG996R_Tower-Pro.pdf).
- Requires 50 Hz (20 ms) period and 1-2 ms duty cycle.

Timer 5 option:
- TIM5_CH1 on PA0.
- Clock source from APB1 @ 64 MHz (latest clock tree config).
- Maximum prescaler of (2^16 - 1) = 65535 brings TIM5 clock rate to 976.577 Hz.
- To achieve 50 Hz, need to count up to 50 / 976.577 = 0.0511992 of timer period.
- For a 32 bit timer, then max count is 0.0511992 * (2^32 - 1) = 219898889.5
- So the closest 