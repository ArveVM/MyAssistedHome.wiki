Read more about solution in:
- Configuration: [[2.1 HA base configuration#solutions main]]
- My config principles: [[1.2 Config Principle]]
<br />
<br />

**Quick overview:**
- [General solutions](#General-solutions)
- [Area-specifig solutions](#Area-specific-solutions)
- [Backend Solutions](#Backend-solutions)
---
<br />
<br />

# General solutions:
- [[Solution Dashboard overview]] - Overview of dashboards, navigate to selected views
- [[Solution Cameras]] - Setup Frigate, connection to cameras and card-setup
- [[Solution Roberto]] - Semi-smartness for 'dumb' robotic lawn mover.
- [[Solution-Plants]] - Get standard settings for each plant, and report thresholds - and present usefull info in cards
- [[Solution-ToDo]] - Create dynamic todo-list on other solutions status-entities (let other solutions poulate this card with tasks and status')
- [[Solution-Mail]] - Which days do we get mail delivered ?
- [[Solution-MinRenovasjon]] - When is the different types of garbage due for pickup ?
- [[Solution Guest wifi code presentation]] - Present guest-wifi logon/QR
- [[Solution Team Tracker]] - Favourite sport-team information
- [[Solution Battery‐status]] - Sorted overview of sensor's battery-status
- [[Solution-Coffeemaker]] - Button turns on 'dumb' coffeemaker, timer turns it off (draft)
- [[Solution-Notify]] - Send messages to speakers (one/floor) and phones (parents/kids/family) (testing)
- Whole house:
  - [[Solution-House-Lights]]
  - All heaters 
  - Temp compare
  - Temp all house
- Heating
  - how to control heating
    - With local thermostat (with input to HA)
    - Without local thermostat
    - "smart-heaters"
- Solution - 'Situational awareness'
  - Weather forecast
  - Sun and Moon
  - Tide
  - Pollen
  - UV
- [[Solution-PowerControl]] - Check/group/control power usage
  - [[Solution-PowerControl-Use]] - Grouping usage now
  - [[Solution-PowerControl-Limit-Hour]] - control hourly usage (within tarriff)  
  - [[Solution-PowerControl-Limit-Mainfuse]] - control concurrent usage (within capacity of mainfuse)  
- Hotwater
  - Hotwater Temp - Price-adjusted heating,   - [Hotwater Temp](https://github.com/ArveVM/HomeAssistantConfig4/blob/master/avm_yaml/packages/solutions/hotwater_temp.md) Adjust hotwater-tank HA-thermostat according to price  
  - Hotwater SoC - State of Charge, time to full charge, kWh stored, kWh to "charge" [Hotwater SoC](https://github.com/ArveVM/HomeAssistantConfig4/blob/master/avm_yaml/packages/solutions/hotwater_soc.md) Calculate hotwater-tank SoC, including charge-time and show stats  
  - Hotwater Salmonella-warning   -     (expand for details)</summary>
- Weather forecast, tide, sun, moon
---
<br />
<br />

# Area-specific solutions:

- [[Solution KidS linen]] - Settings of last changed linen, length until next, length until warning, create and complete todo 
- [[Solution Hallway Nest Hub]] - Local Cast of dashboard to Nest Hub in Hallway
---
<br />
<br />

# Backend Solutions:
- [[Solution HAstats]] - my HA-instance's stats of sensor-count and yaml-line-count development  
- [[Solution AdGuard]] - Enable HA-control of AdGuard
- Network - capacity
- [[Solution HomeServer tools]] - Server - load/capacity
- [[Solution z2m offline devices]] - Zigbee2mqtt device online-check - count, warning, list

