## Inverter Notes
- Sending torque request faster than every 3ms has no effect.
- Recommended in data sheet to send every 10-50ms.
- Has to be faster than heartbeat rate (torque request timeout).

## Key Points from Cascadia Motion CAN Protocol
- Broadcast messages are sent by the controller continuously irrespective of VSM or CAN command mode.