# Google Cast-integration
[Official HA-documentation](https://www.home-assistant.io/integrations/cast/)


## How I use this integration:  

# my implementation: 
---

Add new google-cast-devices to IoT network

upon them getting IP,,  
  in UDMP:
    - add that IP as fixed (reserved) IP in UDMP 
    - rename-device according to naming standards
    - add IP to "Port and IP groups / Chromecasts" (in firewall settings)
    - restart HA to get mDNS autodiscovery ???
        or add IP in "new integration"  (must check when adding next google device)

---

## toDo / plans ahead:
- n/a