Node-RED

Purpose: Visual data dashboard and event logging interface

Installation:
bash

bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/install.sh)

Key Nodes:

    MQTT Input - Subscribe to sensor data
    Dashboard Display - Visualize data in real-time
    Storage Nodes - Persist event logs
    Function Nodes - Custom data processing

Example Flow:

    MQTT Input (Subscribe to sensor topics)
    JSON Parse (Convert incoming messages)
    Dashboard Gauge/Chart (Visualize readings)
    Database Output (Store data)
    Event Logger (Log user observations)

Accessing Node-RED:

    URL: http://localhost:1880
    Username: (default anonymous)

Collect Array Program

Purpose: Data collection and preprocessing on Raspberry Pi

Features:

    Reads Sense Hat sensors at configurable intervals
    Calculates rolling averages using deque
    Publishes data to MQTT broker in JSON format
    Error handling and logging

Key Functions:
Python

def read_sensors():
    """Read all sensor data from Sense Hat"""
    temperature = sense.get_temperature()
    humidity = sense.get_humidity()
    pressure = sense.get_pressure()
    return {
        'temp': temperature,
        'humidity': humidity,
        'pressure': pressure
    }

def calculate_rolling_average(data_deque, window_size=10):
    """Calculate rolling average using deque"""
    return sum(data_deque) / len(data_deque)

def publish_data(client, topic, data):
    """Publish data to MQTT broker"""
    payload = json.dumps(data)
    client.publish(topic, payload)

Configuration:
Python

MQTT_BROKER = "localhost"
MQTT_PORT = 1883
MQTT_TOPIC = "sensors/river"
READ_INTERVAL = 5  # seconds
WINDOW_SIZE = 10  # rolling average window
