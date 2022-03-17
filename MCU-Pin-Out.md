## VCU Pin Diagram

```
                                                                  CN7
                                                                |01|02|
                                                                |03|04|
                                                                |05|06| VREFP
                  CN8                                           |07|08| GND
             NC |01|02|                                         |09|10|
          IOREF |03|04|                                         |11|12|
          RESET |05|06|                                         |13|14|
           +3V3 |07|08|                                         |15|16|
            +5V |09|10|                                         |17|18|
            GND |11|12|                                         |19|20|
            GND |13|14|
            VIN |15|16|                                    VDDA |01|02|
                                                           AGND |03|04|
     ADC1_INP15 |01|02|                                     GND |05|06|
                |03|04|                                         |07|08|
      ADC2_INP5 |05|06|                                         |09|10|
                |07|08|                                         |11|12|
                |09|10|                                         |13|14|
                |11|12| GND                                     |15|16|
 READY_TO_DRIVE |13|14|                                     GND |17|18|
          FAULT |15|16|                                         |19|20|
         BUZZER |17|18|                                         |21|22| GND
                |19|20|                                         |23|24|
                |21|22|                                         |25|26|
            GND |23|24|                                     GND |27|28|
         CAN_RX |25|26|                                         |29|30|
         CAN_TX |27|28|                                         |31|32| 
                |29|30|                                         |33|34|
                  CN9                                            CN10
```

## Description of Pin Functions

| Signal Name       | Direction | Function                                                       |
|-------------------|-----------|----------------------------------------------------------------|
| `READY_TO_DRIVE`  | Input     | On rising edge VCU enters ready-to-drive state                 |
| `FAULT`           | Output    | Driven low in critical fault condition                         |
| `BUZZER`          | Output    | Driven high for 2 seconds before entering ready-to-drive state |
| `ADC1_INP15`      | Input     | First analogue throttle input                                  |
| `ADC2_INP5`       | Input     | Second analogue throttle input                                 |


## Built-In LEDs

| Signal Name      | On                         | Off              | Flashing       |
|------------------|----------------------------|------------------|----------------|
| `RED_LED`        | Waiting for ready-to-drive | Normal operation | Critical fault |
| `YELLOW_LED`     |                            |                  |                |
| `GREEN_LED`      |                            |                  |                |

## CAN

| Signal Name       | Direction | Function                                                       |
|-------------------|-----------|----------------------------------------------------------------|
| `CAN_RX`          | Input     | CAN rx                                                         |
| `CAN_TX`          | Output    | CAN tx                                                         |