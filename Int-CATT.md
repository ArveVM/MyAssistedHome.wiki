### Why  
- For permanent cast to dashboard, want local solution as option to using Chromecast where initiation is not loacl
- [CATT](https://github.com/skorokithakis/catt) enables local casting

<br/>

Focus so far have been on: 
- Setup catt, get continously casting/recasting,, simple dashboard to nest-hub

#### Optional integrations:
- [Google Cast](https://www.home-assistant.io/integrations/cast/) - requrire setup external access 
- [HACS Dash-Cast](https://github.com/AlexxIT/DashCast) - not tested, got assistance from my command-line-nijas to setup catt directly ;)


<br/>

### Credits/inspiration:
- ThomasH
- https://github.com/skorokithakis
- https://www.welcometothefuture.one/videos/catt-and-home-assistant


<br/>

## How it works (for me):
- [1 Install CATT](#1-install-catt) - install catt in the HA-core-doker 
- [2 Install HA-catt-fix](#2-install-ha-catt-fix) 
- [3 Dedicated HA-user](#3-dedicated-ha-user)   - create non-admin local-only user, logon without pwd on cast-devices
- [4 User menu-settings](#4-user-menu-settings) - hide header and sidebar

- [5 Cast-device settings](#5-cast-device-settings) - ensure no need for login, start cast, control

_____________

<br/>

### 1 Install CATT

Install is configured and run from  Packages/Integrations-folder,, catt.yaml file; [catt.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/packages/integrations/catt.yaml) 
- Shell commands to first uninstall and then install catt, 
- Shell command to kill stray cats (when catt start lots of processes in container - known bug)
- Automation to trigger install at startup (will ensure installation of latest version, even after updating HA-core
Housekeeping:
- Command line sensor to count current catt-processes,, 
- Automation to kill stray catt processes (kill all if there are strays,, then the other automation will start up fresh)

<br/>
<br/>

### 2 Install HA-catt-fix
- Use HACS:
  - Frontend install; [ha-catt-fix](https://github.com/swiergot/ha-catt-fix) 
- This will to stop re-casting-blink each 10min?

<br/>
<br/>

### 3 Dedicated HA-user
- Create dedicated HA-user for casting
  - only login from local network
  - not Admin
<img width="500" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/66bcb424-9c98-45ce-bbd6-b2fc3b011c63">

<br/>
<br/>

### 4 User menu-settings
- Use [Browser Mod](https://github.com/thomasloven/hass-browser_mod) to Hide-sidebar like this;
<img width="800" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/d7a17979-1b83-4d86-84d2-904f67bf2fa3">
<br/>
- Do the same with Hide-header

<br/>
<br/>

### 5 Cast-device settings
- for each device to cast to:
  - in [configuration.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/configuration.yaml) setup the following:
    - setup auth-providers: with IP of decvice as trusted_network in configuration.yaml
      - Be aware that the auth_provider MUST be registered in configuration.yaml, and not included via packages :)
      - And the IP of hte nest-hub must be added under 'trusted_networks'
    - setup dedicated user as trusted user to enable auto-logon 
<img width="800" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/68965a3d-3970-4b28-a095-fe63180b906e">


<br/>
<br/>

## Issues
- sometimes CATT-process get stuck at 100% and re-launces another process - so it might kill the server
- kick the process in terminal/commandline on server (replace [PID] with process ID of the catt-process(es) that is stuck at 100%
```
kill -9 [PID]

or

killall catt

```



## Improvements planned/project queue:
- Check why 

## Solution history:
Nov 2023: Added functionality to track stray cats and to killall processes if stray cats appear (rogue catt processes - known bug)
Sept 2023: Improved card, improved solution documentation
May 2023: Initial setup

<br/>
<br/>
<br/>
<br/>
<br/>

old shit:
_____________





---
Current test in packages:

```ruby
# https://community.home-assistant.io/t/google-nest-hub-as-dashboard-with-dashcast-add-on/460217
# Mark that the auth_provider MUST be registered in configuration.yaml, and not included via packages :)



shell_command:
  # cast_living_room_display: "catt -d 'Living Room' cast_site 'http://192.168.1.x:8123/lovelace/0'"
  hallway_nest_hub_cast1: "catt -d 'Hallway Nest Hub' cast_site 'http://192.168.2.141:8129/nest-hub/nest_hub'"

input_boolean:
  hallway_nest_hub_recast:
    name: Hallway Nest Hub recast
    icon: mdi:magic-staff


script:
  hallway_nest_hub:
    alias: Hallway Nest Hub
    sequence:
      - choose:
          - conditions:
              - condition: template
                value_template: "{{ state_attr('media_player.hallway_nest_hub', 'app_name') != 'DashCast' }}"
              - condition: state
                entity_id: input_boolean.hallway_nest_hub_recast
                state: "on"
            sequence:
              - service: media_player.volume_set
                data:
                  volume_level: 0
                target:
                  entity_id: media_player.hallway_nest_hub
              - service: shell_command.hallway_nest_hub_cast1
              # - service: dash_cast.load_url
              #   data:
              #     entity_id: media_player.hallway_nest_hub
              #     url: http://192.168.2.141:8129/nest-hub/nest_hub      # This URL should be viewable from 
              #     force: true



automation:
  - id: 2a778068-6620-4ae7-8a29-ed7097509333
    alias: "_Hallway nest hub recast"
    description: ""
    trigger:
      - platform: template
        value_template: "{{ state_attr('media_player.hallway_nest_hub', 'app_name') != 'DashCast' }}"
    condition: 
      - condition: state
        entity_id: input_boolean.hallway_nest_hub_recast
        state: "on"
    action:
      - service: script.hallway_nest_hub  # The script above
        data: {}
    mode: single

```
---

















cast nest hub  192.168.20.23


guide used:  https://www.welcometothefuture.one/videos/catt-and-home-assistant

testing on HA-core-test,, just using terminal from Core/docker

pip3 install catt:

<img width="739" alt="image" src="https://user-images.githubusercontent.com/96014323/218704974-f00bde59-a2a7-4679-8e4b-9afb562d0aa4.png">




Add user


https://community.home-assistant.io/t/using-catt/130332/578

config;
https://community.home-assistant.io/t/using-catt/130332/127



display language:

https://community.home-assistant.io/t/set-regional-locale-settings-when-casting-to-google-nest-hub/475019


cast sh

https://community.home-assistant.io/t/automatically-cast-home-assistant-to-nest-hub/132792/41


catt-guide:
https://vninja.net/2022/01/05/homeassistant-google-nest-hub-2nd-gen/



auth_providers:
https://www.home-assistant.io/docs/authentication/providers/



bug-report:
https://github.com/home-assistant/home-assistant.io/pull/26268?fbclid=IwAR3bdgx6O76Jwws-OqdoMXNJ5Ce_WTQc_UH4Z6DuMQkvsJJOxk61rZ6lSWA




