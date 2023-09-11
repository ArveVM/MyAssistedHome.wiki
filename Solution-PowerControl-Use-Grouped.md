Functionality required 
1. HACS PowerCalc integration - for easy grouping energy- and utility-meter-sensors 
4. Dashboard yaml-dashboard (but you can copy dashboard-code to UI-dashboard/card How it works 
Create total usage based upon reading from power-meter (EvaHan - Zigbee - Mqtt) 
grouping what is under control (power-metering), 
calculating some fixed, 
and using PowerCalc on the rest that is possible to estimate based upon states. 
Will try to calculate ungrouped

---

                                               
# Power Control Use
### Why??  
- Get control over instant usage, grouped by major consumption-groups
- Logg historic usage.
<br />


## How it works (for me):
- Created sensors to get total consumption
- Adding groups for type of consumption, adding all power-metered sensors to applicable group
  - Creating "unlogged" as the difference between total and specified in groups
- Created cards for presentation, both instant usage and breakdown on groups.
<br />
<br />

## Use overview
|Card preview | Card |Config  |
| --------| ------------ |----- |
|<img width="224" alt="image" src="https://user-images.githubusercontent.com/96014323/221350637-1ab5aa45-7484-4a27-83f6-f2546ca94904.png"> | pwrctrl_use_price_card.yaml |- n/a |
|<img width="252" alt="image" src="https://user-images.githubusercontent.com/96014323/221350710-f586fd62-60f6-4f4f-810a-1855be0b2094.png"> | pwrctrl_use_card.yaml |- n/a |
|<img width="235" alt="image" src="https://user-images.githubusercontent.com/96014323/221351081-69be65de-e401-403a-8501-e4dff239cbe2.png">|pwrctrl_use_history_card.yaml| |



toDo:
- Rename tabbed card to use_main_card
- Rename use_card to use_grouped_card
- add screenshots and links to card-yaml



One tabbed card to gather sub-solutions in one view. Added one tab for documentation
<br />
<br />
<br />

### Why  
- Just write some words on why,,

<br/>

Focus so far have been on: 
- clarify what has been priority

<br/>

### Credits/inspiration:
- add names/links

<br/>

### Requirements/install tips/troubleshooting:
<details>
  <summary> Click to unfold list of booring requirements, tips etc </summary>

  ### [How to copy/install one of my solutions](https://github.com/ArveVM/MyAssistedHome/wiki/2.1-HA-base-configuration#how-to-copyinstall-one-of-my-solutions)
  <br/>

  ### Functionality used (other than what is builtin in my version of HA):
  - Powercalc-integration
  - HACS: Lovelace-Mushroom card-package
  - HACS: browser mod - for popup-functionality
  - HACS: custom:multiple-entity-row
  - HACS: custom:fold-entity-row
  - HACS: custom:auto-entities
  - [Packages-folder](https://github.com/ArveVM/MyAssistedHome/wiki/2.1-HA-base-configuration#packages-core-structure), to copy entire yaml-config in one file
  - [YAML-dashboard](https://github.com/ArveVM/MyAssistedHome/wiki/2.2-HA-Presentation#both-gui-and-yaml-dashboard) - easy share config, can use !include and re-use cards
    - as an option you can copy dashboard-config to UI-dashboard/card - but not if !include is used,,

  <br/>
 
  #### template-editor test-code:
  n/a

  ---

</details>

<br/>

## How it works (for me):
- Powercalc integration to create groups. 
- card (see below)
  - se stats for blockages etc
  - link to github-wiki for further documentation

<br/>


| Card/chip preview |        Card      |    Config      |    Use case(s)    |
| ----------------- | ---------------- |--------------- |------------------ |
| X | |sensor.evahan_power| instant total consumption i W from power-meter - provided by zigbee2mqtt from the [Evahan](https://www.zigbee2mqtt.io/devices/HSE2905E.html)|
|     | X       |sensor.pwrctrl_use_inst_energy|create Energy from Power (EvaHan only updates Energy hourly, so need an instant energy-sensor)|
|     | X       |sensor.pwrctrl_use_inst_energy_hourly | sum of used energy so far this hour|
|     | X       |sensor.pwrctrl_use_grouped | sum of many groups of power-sensors |
    
|     | X       |    |tons of sensors named something sensor.hastats_ebd_* |
|     | X       |sensor.hastats_ebd_total_checksum|   - counts sum of grouped-sensors in sensors against total number of sensors and if not 0 then you are missing sensor-count for one "entity-type"|


<br/>

## Improvements planned/project queue:
- More graphs ?
- Get wife and kids in on the actual consumption used,,

<br/>

## Solution history
- Sept 2023: Moved grouped consumption to separate yaml. Improved card, better overview of timer, improved solution documentation
- Februaryt 2023: Initial setup  