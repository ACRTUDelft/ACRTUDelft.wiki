# engineControl #
|||
|---|---|
| Package | acr_hardware |
| Language | c++ |
| Subscribed to | - `cmd_vel` |
| Publishes on | |

This node converts Twist messages on `cmd_vel` to engine inputs.
The node has two running modes:
- normal: two engines each controlling one side of the vehicle.
- tripod (default): two engines, one controlling forward speed and one for rotation.

Enable normal mode by using `-normal` as run argument.