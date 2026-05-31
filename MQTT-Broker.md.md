## MQTT Broker

Purpose: Message distribution between Raspberry Pi and Node-RED

# Popular Options:

    Mosquitto - Lightweight, open-source broker
    HiveMQ - Cloud-based MQTT broker
    EMQ - Enterprise-grade broker

Installation (Mosquitto on Linux):
bash

sudo apt-get install mosquitto mosquitto-clients
sudo systemctl start mosquitto
sudo systemctl enable mosquitto

# Basic Configuration:
Code

# /etc/mosquitto/mosquitto.conf
listener 1883
allow_anonymous true

Verify Installation:
bash

mosquitto_sub -h localhost -t "test/topic" &
mosquitto_pub -h localhost -t "test/topic" -m "Hello"
