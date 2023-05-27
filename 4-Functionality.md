As from my config-principles; addons and integrations are the enablers of functionality.
Only those with some level of config or interest for myself/others are documented.
<br />
<br />

**Quick overview:**

- [General](#general)
- [Integrations - HA-official](#integrations---ha-official)
- [Integrations - HACS](#integrations---hacs)
- [Frontend - HACS](#frontend---hacs) - HA/HACS/unRaid
- [Add-ons](#add-ons)
---
<br />
<br />


# General: 
- HA setup with home-zone etc registered in GUI
- [HA-documentation; secrets.yaml](https://www.home-assistant.io/docs/configuration/secrets/#using-secretsyaml) - setup to store passwords/area/private info in file not shared - and use references to it in rest of config
---
<br />
<br />

# Integrations - HA-official: 

### Those with YAML-config and/or documentation:
|Name/link   |My Implementation | Why  |
|------------|---------------|------|
|[Deafult Config](https://www.home-assistant.io/integrations/default_config/) | [default_config.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/avm_yaml/packages/integrations/default_config.yaml)| Adding/tweeeking default HA-functionality,, ,se yaml-file for config/comments |
|[Template](https://www.home-assistant.io/integrations/template/)|All over| Create sensors based upon all sorts of other sensor-data/entities <br /> [Advanced Templating](https://www.home-assistant.io/integrations/template/) - is also used directly in triggers/states in automations/script/dashboards etc |
|[Dashboard/Lovelace](https://www.home-assistant.io/dashboards) <br /> [Combine GUI and YAML-dashboards](https://www.home-assistant.io/dashboards/dashboards)|[lovelace.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/avm_yaml/packages/integrations/lovelace.yaml)| Enable both GUI and YAML-dashboard |
|[Recorder](https://www.home-assistant.io/integrations/recorder)|[recorder.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/avm_yaml/packages/integrations/recorder.yaml)| Define scope of DB-storage|
|||
|[Bluetooth](https://www.home-assistant.io/integrations/bluetooth) |[[Int-Bluetooth]]|Enable Bluetoot-functionality for other integrations|
|[Inkbird](https://www.home-assistant.io/integrations/inkbird) |[[Int-Inkbird]]|Temp sensors for fridge/freezers and bbq|
|[BTHome](https://www.home-assistant.io/integrations/bthome) |[[Int-BTHome]]|Temp sensors with display|
|||
|[Shelly](https://www.home-assistant.io/integrations/shelly/)|[[Int-Shelly]]| Integrate Shelly-pucks, bulbs and power-sockets
|[Logitech Harmony Hub](https://www.home-assistant.io/integrations/harmony)|[[Int-Logitech-Harmony-Hub]] | Hub for remote-control |
|[Notifications for Android TV](https://www.home-assistant.io/integrations/nfandroidtv)|[[Int-Notify-AndroidTV]] | Pass messages to GoogleTV |
|||
|Logger|[logger.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/avm_yaml/packages/integrations/logger.yaml) | Define log-level for HA and specific components|
|[System Monitor](https://www.home-assistant.io/integrations/systemmonitor)| [system_monitor.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/avm_yaml/packages/integrations/system_monitor.yaml)| HA-internal measurement, cpu-use, disk free, memory usage|
|Glances|add integration, no username/pwd|Metrics/KPI's from unRaid server|
|[NUT](https://www.home-assistant.io/integrations/nut/)|[[Int-NUT]]| UPS management|
|[tts](https://www.home-assistant.io/integrations/tts)|[tts.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/avm_yaml/packages/integrations/tts.yaml)| enable text to speeach on google-mini's|
|[Time & Date](https://www.home-assistant.io/integrations/time_date)| [time_and_date.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/avm_yaml/packages/integrations/time_and_date.yaml)| Add "normal dates" to HA|
|[Times of the day](https://www.home-assistant.io/integrations/tod/)|[times_of_the_day.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/avm_yaml/packages/integrations/times_of_the_day.yaml)| Add "time-definition-booleans" to HA|
|[Google Cast](https://www.home-assistant.io/integrations/cast/)|[Int-Google Cast)    (https://github.com/ArveVM/MyAssistedHome/wiki/Int-Google-Cast)

- Google Assistant
- Homeassistant
- Http
- Times of the day
<br />
<br />



### Pending cleanup:

- [AdGuard](https://www.home-assistant.io/integrations/adguard/) Integration to AdGuard docker in unRaid - see Adguard-solution for my usage

- ESPHome
- Google Calendar
- Meterologisk institutt
- Mobile App
- Mosquitto broker (MQTT)   (note that Mosquitto is both an add-on and an integration :))
- Netatmo
- Sun
- Uptime
- WLED
<br />
<br />

### All with GUI-config:
(most which is self-explaintory thorugh official doc. For documentation- see above)


---
<br />
<br />

# Integrations - HACS:
HACS is acronym for Home Assistant Community Store - https://hacs.xyz/
[What can HACS do?](https://hacs.xyz/docs/basic/getting_started#what-can-hacs-do)

**PS; there are also repositories added manually and installed/maintained through HACS, but I still list them as HACS-integrations (since they are maintanied within that scope for me) - see readme for each HACS-integration for specifications on how to install etc etc**

Doc-requ:
### Those with YAML-config and/or documentation:
|Name/link   |My Implementation | Why  |
|------------|---------------|------|
|[PriceAnalyzer](https://github.com/erlendsellie/priceanalyzer)|[[IntHACS-PriceAnalyzer]]|Nordpool-spot prices with a bunch of analytical input. <br /> Including blueprints etc for easy adoptation|
|[PowerCalc](https://github.com/bramstroker/homeassistant-powercalc)|[powercalc.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/avm_yaml/packages/integrations/powercalc.yaml)|Add power-sensors and power-aggregation|
|[Lovelace_gen](https://github.com/thomasloven/hass-lovelace_gen) || enable passing of variables to cards (among othther brilliant functionality)|
|||
|[Monitor Docker](https://github.com/ualex73/monitor_docker)|[monitor_docker.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/avm_yaml/packages/integrations/monitor_docker.yaml)| Present status of a few unRaid-dockers in HA|

### Those with GUI-config and/or no documentation:
- [Browser_mod2](https://github.com/thomasloven/hass-browser_mod) used "everywhere" for pop-up functionality 
- [Frigate](https://github.com/blakeblackshear/frigate-hass-integration)
- [EnergyScore](https://github.com/knudsvik/EnergyScore) - Some wodo-calculation of how well we manage to utilize cheapest hours - [PwrCtrl_EnergyScore.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/avm_yaml/packages/solutions/pwrctrl/pwrctrl_energyscore.yaml)
- [Easee EV Charger](https://github.com/fondberg/easee_hass)
- [Volkswagenn We Connect ID](https://github.com/mitch-dc/volkswagen_we_connect_id)
- [start_time](https://github.com/AlexxIT/StartTime) - used in HAstats-integrations (to count number of integrations loaded, and present their startup-times
- [OpenPlantbook](https://github.com/Olen/home-assistant-openplantbook) - Let Plant get data from openplantbook, input to thresholds
- [Home Assistant Plant](https://github.com/Olen/homeassistant-plant) -  Create devices of plants, get data from openplantbook, create thresholds, present in card
- [Team Tracker](https://github.com/vasqued2/ha-teamtracker)
- [Norwegian Tide](https://github.com/tmjo/ha-norwegiantide)
- [Nordpool](https://github.com/custom-components/nordpool)
- [Posten](https://github.com/BobTheShoplifter/HomeAssistant-Posten)
- [Min Renovasjon](https://github.com/eyesoft/home_assistant_min_renovasjon)
**Huge thanks to the creators of those integrations!!**

---

<br />
<br />
 
# Frontend - HACS: 
- [ApexCharts-card](https://github.com/RomRider/apexcharts-card)
- [Auto-entities](https://github.com/thomasloven/lovelace-auto-entities)
- [stack-in-card](https://github.com/custom-cards/stack-in-card) - add multiple card into one card (see exampes on room/area-cards)
- [tabbed card](https://github.com/kinghat/tabbed-card) - see example on any area heating card)
- [Flower Card](https://github.com/Olen/lovelace-flower-card/) - Present plant in card, showing name, picture, thresholds
- mini-graph-card
---
<br />
<br />

# Add-ons:

## Add-ons - HA official

- GoogleDrive backup
- Samba share
- Terminal & SSH
- File Editor - edit yaml-files
- Depricated ones, replaced by Dockers in unRaid:
  - ESPHome 
  - Mosquitto broker 
  - DNSmasq (replaced by Adguard)
  - Duckdns (replaced by ngnix)
  - Let's encrypt (replaced by ngnix/used within ngnix)

## Add-ons - HACS
- Studio Code Server - edit yaml-files, sync config to GitHub
- Chrony (depricated, replaced by ntp on unRaid
<br />
<br />

## Add-ons - unRaid Dockers:

- AdGuard  (DNS, web-filtering)
- Ngnix-reverse-proxy   (Enable external access; create ssl-sertificate, guide ssl-traffic to right IP internally (require duckdns+fw-port-forwarding setup)
- Zigbee2mqtt
- Mosquitto (mqtt-broker)
- Frigate (NVR)
- VS-code (for unRaid Dockers) 
  - with the [Home Assistant Configuration Helper extension](https://marketplace.visualstudio.com/items?itemName=keesschollaart.vscode-home-assistant)
  - and "sync/sharing" to my public GitHub-repo enabled  (this actal repo) :) 
- test - HA
- Homepage - web-page with grouped shortcust to all self-hosted stuff (including HA and all HA-tools)
- Glances [[unRaidDocker-Glances]]
- HDDTemp (addon to Glances to get Hard-drive temperatures)
- Unraid-API (enable docker contro (on/off) and some info on each dockerl
- Duplicacy - backup-tool
<br />

***
