#!/usr/bin/env python3
from sense_hat import SenseHat

sense = SenseHat()

# Test temperature sensor
print(f"Temperature: {sense.get_temperature()}°C")

# Test humidity sensor
print(f"Humidity: {sense.get_humidity()}%")

# Test pressure sensor
print(f"Pressure: {sense.get_pressure()} hPa")