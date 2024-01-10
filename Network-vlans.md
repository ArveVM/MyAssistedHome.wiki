## Why?
Separate vlan for different manufacturers devices,,, since some require internet and is a device that has some firmware and a supplier that can push firmware - it is safest to do some network segregation


## What?
Separate vlan for different type of devices. 
Since my network-skills are rather limited, and to simplify future maintenance (and understanding), I've chosen a bit more granular and detailed segregation which is a bit hazzle to set up. Hopefully will give better overview of rules in the long run.

each vlan have separate port-definitions and firewall rules for that particular type/manufacturers devices, so it is easier to control what is alowed

## Drawback:
Limit connectivity/control,, like the Sonos-app and control of sonos-devices through the app is only available in the new vlan,, so not from my normal mobile/pc vlan. However, Spotify and HA see the sonos-devices on the new vlan just perfectly

## How?
General rules:
- for all vlans: IP-range=vlanID, domain=local,Default Gateway=Auto, DNS=192.168.2.141 and 192.168.2.1, 
- if NTP then 192.168.2.141 
- if DNS then allow-rule for range to dns-server/port 
- E&R=EstablishedAndRelated 
- all internal ranges start with 192.168.

 
|Vlan|Range|Description/ <br />purpose | DNS | Multi-<br/>cast|NTP|Allow | Deny         |Comment |
|----|-----|---------------------------|-----|----------------|---|------|--------------|--------|
|Default|2.0/24|Gateway, server/HA, switches| X |   X            | X |      |              |        |
|  4 | 4.0/24| VPN L2TP                |  X  |   X            | X |      |              | igmp?  |
| 10 |10.0/24| Clients-non-filtered    |  X  |   X            | X |      |              | igmp?  |
| 11 |11.0/24| Kidz                    |  X  |   X            | X |      |              |        |
|    |       |                         |     |                |   |      |              |        |
| 20 |20.0/24| IoT 'general'           |  X? |   X   ??       |   | E&R  | All_Local_IP |        |
| 21 |21.0/24| IoT-sonos               |     |   X            |   | E&R <br/> HA_servers: TCP, SonosPorts(1440,1443,4444) | All_Local_IP | Sonos-app work only in this vlan!
| 22 |22.0/24| IoT-gCast               |     |   X            |   | E&R <br/> Nesthub to HA,<br/> - lots of ports | All_Local_IP |        |
| 23 |23.0/24| IoT-dLink   (NoT?)      |  X  |                |   | E&R  | Any-Any |        |
| 29 |29.0/24| guest (IoT)             |     |                |   |      | All_Local_IP |        |
| 30 |30.0/24| IoT-shelly              |  X  |   X            | X | E&R <br/> HA_servers: UDP, PortGr=Shelly(5683) <br/>HA_servers:PortGr=MQTT(1883) | Any-Any||
| 31 |31.0/24| NoT-simicam             |     |                |Yes | E&R | Any-Any      | manually configured ntp-ip |
| 32 |32.0/24| NoT-espHome             |     |   X            |Yes | E&R | Any-Any      |        |
| 33 |33.0/24| NoT-reolink             |  X  |                |    | E&R | Any-Any      | IP reservations, IP in Frigate/go2rtc-config|
| 43 |43.0/24| TestSubnet              |  X  |   X            |Yes | E&R <br/> HA server, Shelly | Any-Any | |


## Shelly
IP's for fw-update, added to group ShellyCloudFW update

Gen1 - ShellyPlugS 23.251.142.183 
Gen2 - Shelly+1    34.79.102.148


## Thanks - support
- KennethM - personal support-  knowledge-transfer  :)
- NetworkChuck [Docker networking](https://www.youtube.com/watch?v=bKFMS5C4CG0&t=10s) 
