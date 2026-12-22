# Servo Motor Control with Raspberry Pi (Lab 05)

Controlling a servo motor from a Raspberry Pi, as part of a lab on using ultrasonic sensor input to drive an actuator.

## Hardware

- Raspberry Pi
- Servo motor (signal on GPIO 17)
- HC-SR04 ultrasonic sensor
- 220 ohm resistor, breadboard, jumper wires
- External power supply for the servo

## Code

`servo_control.py` uses `gpiozero` with the `pigpio` pin factory for accurate PWM and moves the servo between 120 and 60 degrees every second.

Run (with the pigpio daemon started):

```bash
sudo pigpiod
python3 servo_control.py
```

## Problems faced and fixes

- **Servo did not move:** wrong GPIO pin mapping and incorrect PWM signal. Fixed by checking the pin configuration and using the pigpio pin factory.
- **Unstable power:** the servo drew more current than the Pi could supply. Fixed with an external power source and a common ground.
