## Why?
Separate vlan for Sonos/Symfonisk devices,,, since they require internet and is a device that has some firmware and a supplier that can push firmware - it is safest to do some network segregation


## What?
Separate vlan for Sonos-type-devices,, separate port-definitions and firewall rules for that particular manufacturers devices, so it is easier to control what is alowed:
- Vlan has internet access (for firmware etc)
- Multicast
- Allow established and related (other vlans see and can contact)
- port 1400 and 1443 allowed to HA-server

## Drawback:
Sonos-app and control of sonos-devices through the app is only available in the new vlan,, so not from my normal mobile/pc vlan
However, Spotify and HA see the sonos-devices on the new vlan just perfectly

## How?
Wlan;        Anfield with PPSK to 
vlan;        IoT-sonos   vlanID=21
portgroup;   IoT-sonos   ports=1400, 1443

Source: https://www.home-assistant.io/integrations/sonos/#network-requirements
gratitudes to KennethM for vlan tutorials and troubleshooting


## Setup in UnifiDreamMachinePRO:

Network:

<img width="428" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/69c11157-5310-4a70-bae5-46b9ec701fa5">

<img width="418" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/81d37e65-6347-4434-936e-569300a5198b">

<img width="372" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/2b847c18-f589-471e-8e4a-0a7c79c704b4">


Port-group:

<img width="492" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/3aed177f-42bd-42f9-891b-5137ee2c1734">

Firewall-rules:
.. Allow:

<img width="254" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/23fed551-2954-4638-a1f4-c93b5fe7301b">


..then Deny:

<img width="257" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/f04b8392-6ee0-452f-82dc-39ae5f8619a6">



## History/things to do:
#### History:
2023-12: created vlan, ppsk/wlan and group/firwall-rules. Test and verify

