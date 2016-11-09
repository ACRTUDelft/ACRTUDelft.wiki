# cameraToAngle #
|||
|---|---|
| Package | acr_core |
| Language | c++ |
| Subscribed to | - `IR_heatmap` |
| Publishes on | - `sensor_camera`|

Calculates the point of interest (POI) from the images created by the Flir Lepton. This is done using an OpenCV blob detector. The position of the biggest blob is then converted to an angle that represents the POI. 