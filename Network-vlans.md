## Why?
Separate vlan for different manufacturers devices,,, since some require internet and is a device that has some firmware and a supplier that can push firmware - it is safest to do some network segregation


## What?
Separate vlan for different type of devices. 
Since my network-skills are rather limited, and to simplify future maintenance (and understanding), I've chosen a bit more granular and detailed segregation which is a bit hazzle to set up. Hopefully will give better overview of rules in the long run.

each vlan have separate port-definitions and firewall rules for that particular type/manufacturers devices, so it is easier to control what is alowed

## Drawback:
Limit connectivity/control,, like the Sonos-app and control of sonos-devices through the app is only available in the new vlan,, so not from my normal mobile/pc vlan. However, Spotify and HA see the sonos-devices on the new vlan just perfectly

## How?
General rules for all vlans: IP-range=vlanID, domain=local,Default Gateway=Auto, DNS=192.168.2.141 and 192.168.2.1, if NTP then 192.168.2.141

E&R=EstablishedAndRelated
 
|VlanID|Description/ <br />purpose | DNS | Multi- <br />cast|NTP|AllowTo |Deny |Comment |
|------|---------------------------|-----|------------------|---|--------|-----|--------|
|Default | bla                  | | ||||
| 20 | IoT 'general'               |Yes | Yes |||||
| 21 | IoT-sonos |n/a | Yes |n/a| Protocol=TCP <br /> Address Group=HA servers <br /> Port Group=IoT-sonos (1440, 1443) | Address Group=All Local IP | Sonos-app work only in this vlan!
| 22 | IoT-gCast | n/a | Yes |Auto | n/a, only E&R | Port/IPgroup-AllLocalIP-Any||
| 29 | guest | n/a | Yes |Auto | n/a, only E&R | Port/IPgroup-Any-Any||
| 30 | IoT-shelly'                | YES | Yes |Yes |AddressGroup=HA server|Port/IPgroup-Any-Any||
| 31 | NoT-simicam | n/a| Yes |Yes |n/a, only E&R |Port/IPgroup-Any-Any| manually configured ntp-ip |
| 32 | NoT-espHome | n/a | Yes | Yes |n/a, only E&R |Port/IPgroup-Any-Any| |
| 33 | NoT-reolink | Yes | Yes |n/a, only E&R |Port/IPgroup-Any-Any|IP reservations, IP in Frigate/go2rtc-config|
| 43 | NoT 'test' |ha| Yes |Yes |AddressGroup=HA server|Shelly||

