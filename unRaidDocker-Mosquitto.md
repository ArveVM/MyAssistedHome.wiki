## Why?
Get MQTT-hub external from HA to relay mqtt-messages


## How?
add as docker,, see general unRaid 

**Integrated in HA through the MQTT-integration; https://www.home-assistant.io/integrations/mqtt/**
(this integration should have their own documentation which I should cross-link to ,, but I guess I wont get to that anytime soon....)

**Setup Docker:**

<img width="626" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/fb57de8f-0d68-4bcc-9c82-8652d1862de4">

<img width="616" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/91e165b9-6550-4fc4-b55e-05672562f455">

**Setup docker-start-sequence:**
Since Mosquitto need to run before z2m/ha,, (and Frigate) this is how you arrange the dockers for right start-sequence and add a bit of a wait to ensure that Mosquitto is properly started:
<img width="547" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/b2ba5904-8835-466b-8896-a799c5af9a51">
