# Bluetooth Client-Server Temperature Simulation

## Description
This project demonstrates a simple Bluetooth client-server communication in Python using RFCOMM sockets.  
The client sends simulated temperature data to the server every 5 seconds.

## Files
- `server.py` : waits for a Bluetooth client connection and receives temperature data
- `client.py` : connects to the Bluetooth server and sends temperature data every 5 seconds

## Requirements
- Python 3
- Bluetooth enabled device
- Paired Bluetooth devices
- RFCOMM socket support

## How to run
1. Set the Bluetooth MAC address in both `server.py` and `client.py`
2. Start the server:
   ```bash
   python server.py