The specific wiki that helped us with our coding issues was:
https://github.com/GirlsOfSteelRobotics/Docs/wiki/LIDAR-Lite-Distance-Sensor

The LIDAR Lite is supposed to be used with I2C or PWM, but they somehow figured out a way to use it with DIO.  
This is just a summary.

### Wiring (DIO)
There's only three wires you need to worry about:
- Black (Ground)
- Red (5+ V Power)
- Yellow (Mode/Signal)

The DIO input on the RoboRio has three pins that match these.

```
|_____Lidar Lite_____|
  |+    |S        |G
  |     |         |
  |     |--(:::)--|
  |     |         |
| = = DIO Port = = = |
```
Notice that there is a 1k Ohm resistor `--(:::)--` plugged in between the signal and ground wires.

### Code