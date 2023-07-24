# calibrate()
```c++
int calibrate(struct Quadcopter parameters, int bip_time);
```

This calibrate function will calibrate the drone ESCs to make them calibrated the given pulse width. This function takes two parameters:
> `struct Quadcopter parameters`: Is the Quadcopter parameters struct that should be predefined.
>
> `int bip_time`: Should be set to the time (_in seconds_) that the motors take to make the beep sound.

## Examples
```c++
calibrate(parameters, 20000); /*20 s is the time taken by the ESC to make that beep so this calibration process will take 40s (it may vary depending on the ESCs used)*/
```
