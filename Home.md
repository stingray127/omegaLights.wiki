This project came into being because 1: my dorm room lighting is atrocious, and 2: I like building things

So I got 5 meters of brilliant white LED's and hooked up my Echo dot to control them.

Hardware Components:
Raspberry Pi
Echo Dot
Onion Omega 2 w/ Power Dock and Relay Expansion
5m of white LED's (2835's)
LED Power Supply

The Raspberry Pi was reconfigured as a router, and is hosting a Node-Red server as well as an MQTT Broker.

The Onion Omega 2 is connected to the Raspberry Pi wifi network. It has upgraded ram and storage, and is running the lights.py program, which receives MQTT messages and triggers the relays accordingly.

The Echo Dot is just connected to the Raspberry Pi wifi network.





