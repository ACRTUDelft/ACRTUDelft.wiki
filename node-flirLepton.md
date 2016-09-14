# flirLepton #
|||
|---|---|
| Package | acr_hardware |
| Language | c++ |
| Subscribed to |  |
| Publishes on | - `IR_heatmap` |

Converts the datastream from the Flir Lepton to an Image that is published on `IR_heatmap`. 
Lauching the node requires you to specify the used SPI-device (0 or 1).
Supports two image modes:
- normal (default), scale the data for a normal temperature range
- scaled, scale the data between the minimum and maximum values in the image.  
Scaled mode can be enabled by using `--scale` as an argument