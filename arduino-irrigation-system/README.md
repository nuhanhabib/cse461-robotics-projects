# Automated Soil Moisture Monitoring and Irrigation System

Arduino Uno project that waters plants automatically when the soil becomes dry.

Demo video: https://youtu.be/nD7GWEEO6hU

## Hardware

- Arduino Uno
- Soil moisture sensor
- Temperature sensor
- Relay module and water pump
- Buzzer

## How it works

1. The Arduino reads the soil moisture and temperature sensors.
2. If the moisture level is below the set threshold (dry soil), it switches the relay on and the pump starts watering.
3. The buzzer gives an alert.
4. When the soil is moist again, the pump is switched off.

## Code

Add the Arduino sketch (`.ino` file) to this folder.
