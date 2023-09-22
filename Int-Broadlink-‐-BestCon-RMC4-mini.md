Broadlink-integration
[Official HA-documentation](https://www.home-assistant.io/integrations/broadlink)

bought two of this: https://www.aliexpress.com/item/4000223680571.html

## How I use this integration:  
- send IR-function/messages from HA.
- remote turn on/off candle-lights and change effect

tip to install/setup:  https://www.youtube.com/watch?v=lWCHZm9xWno


l functions you want to mimic
  -   NB; can add "non standard" devices and add/teach functions from remotes
- Prereqs:
  - BestXon RMC4 mini installed and powered on (it's a phyisical box)
  - Broadcom App installed on your mobile phone,, and account created
  - Some IR-stuff that need HA controlling (within range of the Hub) - with a remote to learn codes (or google-ability to get the codes

no config in this file,, just explenation on how to setup/reconfigure:


## Setup:
1. on Android phone, installed BroadLink app
   - adopted device in app
   - added to wifi (IoT)
2. Unlock device in app
3. In HA,, the device was auto-discovered:

![image](https://github.com/ArveVM/MyAssistedHome/assets/96014323/1542b3e8-c3f8-4c15-be9a-afb7af118a8d)

4. learn codes    https://www.home-assistant.io/integrations/broadlink/#learning-ir-codes
( copy b64-codes from the .storage-folder and use them,, that way we dont need the secret-broadcom-device)

5. Then add service-calls to activate the codes/functions you want
see kitchen_switch3.yaml for sample
