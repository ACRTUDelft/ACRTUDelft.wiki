# acr_udometer/Udometer
Message used for sending the weather forecast.

- `Header header`, header with the time of the message
- `float32 currentRain`, current rain in mm/h
- `int16 changeTime`, condition change time in minutes from now (5 minute precision) (-1 when no change ahead)
- `float32 newRain`, rain value after the change in mm/h