# Hexapod Parker

A 6-legged walking robot built as a Final Year Project for high school, completed in 2024.
Parker is controlled wirelessly over Bluetooth and supports a full text-based command system as well as gamepad/controller input.

![Full view](Images/Full.jpg)

---

## Hardware

| Component | Details |
|---|---|
| Microcontroller | Arduino Uno R3 |
| PWM Drivers | 2x PCA9685 (address `0x40` left side, `0x41` right side) |
| Servos | 18x MG995 (3 per leg: base, coxa, tibia) — minimum 10 kg/cm, recommended 15 kg/cm+ |
| Battery | LiPo 6V, 8A+ recommended |
| Voltage Regulator | Required if battery voltage exceeds 6V |
| Bluetooth | HC-06 |
| Screws | M2 10mm (motor fixation), M3 10/20/25mm (structure assembly) — ~150 total |

> The bases on each side need to be glued together. The symbol on top of the Upper Base also needs to be glued.

---

## Libraries

- [Adafruit PWM Servo Driver](https://github.com/adafruit/Adafruit-PWM-Servo-Driver-Library)
- SoftwareSerial (built-in)

---

## Command Reference

Commands are sent as text strings over Bluetooth (or via the Serial monitor for debugging).

```
# Walk
walk f <times>              walk forward
walk b <times>              walk backward
walk l <times>              strafe left
walk r <times>              strafe right

# Rotate
rotate r <times>            rotate right
rotate l <times>            rotate left

# Move
move 1 111 90 60 30         move leg 1, all joints to 90/60/30 degrees
move tri lrl 111 90 60 30   move LRL tripod, all joints
move all 111 90 60 30       move all legs, all joints

# Set position
set 0                       zero position (all servos to 0)
set 1                       normal standing position
set 1 fix                   normal position with safe transition
set 2                       walk/rotate ready position
set 2 fix                   walk position with safe transition
set 3                       mix between zero and walk position

# Animations
play spin <times>           oscillate base left/right
play jump <times>           bounce the body up/down
play step <times>           sequential leg lifts
play wave <times>           wave motion side to side

# Turn motors on/off
turn off                    turn off all motors
turn off 0                  go to zero position, then turn off
turn 1 111 off/on           turn motors of leg 1 off or on
turn all 011 off/on         turn coxa+tibia of all legs off or on

# Define
define upc 120              set updates per cycle (default: 40)
define rise 30              set leg rise height
define wt 4                 set walk step count
define rt 2                 set rotate step count

# Info
show info                   print current variable values
show done true/false        toggle "Done" confirmation after each command

# Auto
auto                        execute a random walk or rotation
```

---

## Gamepad / Controller Input

Single-character commands for real-time control:

| Input | Action |
|---|---|
| `F` | Walk forward |
| `B` | Walk backward |
| `L` | Strafe left |
| `R` | Strafe right |
| `S` | Rotate left |
| `C` | Rotate right |
| `T` | Increase speed (walk +2, rotate +1) |
| `X` | Decrease speed (walk -2, rotate -1) |
| `A` | Set position 2 (walk ready) |
| `P` | Turn off motors (position 0) |

---

## Video

You can see Parker in action on the creator's YouTube channel:
https://www.youtube.com/@tontkh/videos

---

## License

Free to use, adapt, and share for non-commercial purposes, provided proper credit is attributed to the original author (MukhitKwo).
