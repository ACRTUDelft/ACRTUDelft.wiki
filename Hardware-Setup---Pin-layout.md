# Pin layout #
The sensors and outputs of the robot are connected through the GPIO pins of the raspberry pi. The way this is done is described in this file. For each hardware component the used pins, connection and pin type are shown and, when applicable, their corresponding constant name. This constant can also be found in the `pins.hpp` file in the acr_hardware package.  
An overview of the locations of the pins can be found [here] (https://drive.google.com/file/d/0B-WnU1Usx0bCT2t4UWFwRm4wNm8/view).

**Flir Lepton**

| Pin | Connection | Type |
|---|---|---|
| 2 | SDA | Input |
| 3 | SCL | Input |
| 7 | CS | Input |
| 9 | MISO | Input |
| 10 | MOSI | Input |
| 11 | CLK | Input |
| P1 | VIN | Input |
| G1 | GND | Input |

**MODULE1**  

| Pin | Connection | Type | Constant |
|---|---|---|---|
| 18 | SERVICE | Input | MOD1_S |
| 23 | INTERACT | Output | MOD1_I |

**MODULE2**

| Pin | Connection | Type | Constant |
|---|---|---|---|
| 27 | SERVICE | Input | MOD2_S |
| 22 | INTERACT | Output | MOD2_I |

**MODULE3**
  
| Pin | Connection | Type | Constant |
|---|---|---|---|
| 4 | SERVICE | Input | MOD3_S |
| 17 | INTERACT | Output | MOD3_I |

**U_LEFT** 

| Pin | Connection | Type | Constant |
|---|---|---|---|
| 16 | ECHO | Input | LU_ECHO |
| 12 | TRIG | Output | ULTRA_TRIG |

**U_FRONT_TOP** 

| Pin | Connection | Type | Constant |
|---|---|---|---|
| 24 | ECHO | Input | FTU_ECHO |
| 12 | TRIG | Output | ULTRA_TRIG |

**U_FRONT_BOTTOM** 

| Pin | Connection | Type | Constant |
|---|---|---|---|
| 20 | ECHO | Input | FBU_ECHO |
| 12 | TRIG | Output | ULTRA_TRIG |

**U_RIGHT** 

| Pin | Connection | Type | Constant |
|---|---|---|---|
| 21 | ECHO | Input | RU_ECHO |
| 12 | TRIG | Output | ULTRA_TRIG |