
## Initialisation



## Ready-to-Drive
The RTOS kernel will not begin scheduling threads until the ready-to-drive procedure is completed. This is handled by the [`ready_to_drive()`](https://github.com/sufst/vcu/blob/main/embedded/SUFST/Src/ready_to_drive.c) function which:
1. Turns on the built-in red LED.
2. Waits for a rising edge on the ready-to-drive input signal.
3. Drives the buzzer output pin for the number of seconds specified by `READY_TO_DRIVE_BUZZER_TIME`.
4. Turns off the built-in red LED.

The ready-to-drive input signal can be overridden for testing by setting `READY_TO_DRIVE_OVERRIDE` in the configuration header which will use the 'USER' button on the dev board as a replacement for the ready-to-drive signal. The behaviour of the process is otherwise the same.