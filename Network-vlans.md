## Why?
Separate vlan for different manufacturers devices,,, since some require internet and is a device that has some firmware and a supplier that can push firmware - it is safest to do some network segregation


## What?
Separate vlan for different type of devices. 
Since my network-skills are rather limited, and to simplify future maintenance (and understanding), I've chosen a bit more granular and detailed segregation which is a bit hazzle to set up. Hopefully will give better overview of rules in the long run.

each vlan have separate port-definitions and firewall rules for that particular type/manufacturers devices, so it is easier to control what is alowed

## Drawback:
Limit connectivity/control,, like the Sonos-app and control of sonos-devices through the app is only available in the new vlan,, so not from my normal mobile/pc vlan. However, Spotify and HA see the sonos-devices on the new vlan just perfectly

## How?
General rules for all vlans: IP-range=vlanID, domain=local,Default Gateway=Auto, DNS=192.168.2.141 and 192.168.2.1, 

if NTP then 192.168.2.141
if DNS then allow-rule for range to dns-server/port
E&R=EstablishedAndRelated
 
|VlanID|Description/ <br />purpose | DNS | Multi-<br/>cast|NTP|AllowTo |Deny |Comment |
|------|---------------------------|-----|----------------|---|--------|-----|--------|
|Default|Gateway, server/HA, switches| X |   X            | X |        |     |        |
| 10 | Family                      |  X  |   X            | X |        |     | igmp?  |
| 11 | Kidz                        |  X  |   X            | X |        |     |        |
| 20 | IoT 'general'               |  X? |   X   ??       |   |        |     |        |
| 21 | IoT-sonos                   |     |   X            |   | Protocol=TCP<br/> Address Group=HA_servers<br/> Port Group=IoT-sonos (1440, 1443, 4444) | All_Local_IP | Sonos-app work only in this vlan!
| 22 | IoT-gCast                   |     |   X            |   | E&R    | All_Local_IP | |
| 29 | guest (IoT)                 |     |                |   | E&R    | All_Local_IP | |
| 30 | IoT-shelly'                 |  X  |   X            | X | Protocol=UDP<br/> Address Group=HA_servers<br/> Port Group=Shelly (5683) Protocol=All??<br/> Address Group=HA_servers<br/> Port Group=MQTT (1883) | All_Local_IP||
| 31 | NoT-simicam                 |     |                |Yes | E&R   | Port/IPgroup-Any-Any| manually configured ntp-ip |
| 32 | NoT-espHome                 |     |   X            | Yes | n/a, only E&R |Port/IPgroup-Any-Any| |
| 33 | NoT-reolink                 |  X  |                | E&R | Port/IPgroup-Any-Any|IP reservations, IP in Frigate/go2rtc-config|
| 43 | NoT 'test'                  |  X  |   X            | Yes | AddressGroup=HA server|Shelly||

