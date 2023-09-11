### Why??  
- Get control over instant usage, grouped by major consumption-groups
- Logg historic usage.

<br/>


### Credits/inspiration:
- Powercalc, Awsomegarage, ErlendSellie, Thomas, Kim

<br/>

### Requirements/install tips/troubleshooting:
<details>
  <summary> Click to unfold list of booring requirements, tips etc </summary>

  ### [How to copy/install one of my solutions](https://github.com/ArveVM/MyAssistedHome/wiki/2.1-HA-base-configuration#how-to-copyinstall-one-of-my-solutions)
  <br/>

  ### Functionality used (other than what is builtin in my version of HA):
  - HACS PowerCalc integration - for easy grouping energy- and utility-meter-sensors 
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
- Created sensors to get total consumption
  - HACS PowerCalc integration - for easy grouping energy- and utility-meter-sensors 
  - Adding groups for type of consumption, adding all power-metered sensors to applicable group
  - Creating "unlogged" as the difference between total and specified in groups
  - Created cards for presentation, both instant usage and breakdown on groups.
- card (see below)
  - se stats for blockages etc
  - link to github-wiki for further documentation

<br />

## Use overview
|Card preview | Card |Config  |
| --------| ------------ |----- |
|<img width="224" alt="image" src="https://user-images.githubusercontent.com/96014323/221350637-1ab5aa45-7484-4a27-83f6-f2546ca94904.png"> | pwrctrl_use_price_card.yaml |- n/a |
|<img width="252" alt="image" src="https://user-images.githubusercontent.com/96014323/221350710-f586fd62-60f6-4f4f-810a-1855be0b2094.png"> | pwrctrl_use_card.yaml |- n/a |
|<img width="235" alt="image" src="https://user-images.githubusercontent.com/96014323/221351081-69be65de-e401-403a-8501-e4dff239cbe2.png">|pwrctrl_use_history_card.yaml| |


<br/>


| Card/chip preview |        Card      |    Config      |    Use case(s)    |
| ----------------- | ---------------- |--------------- |------------------ |
| X | |sensor.evahan_power| instant total consumption i W from power-meter - provided by zigbee2mqtt from the [Evahan]


<br/>

## Improvements planned/project queue:
- More graphs ?
- Get wife and kids in on the actual consumption used,,
- and using PowerCalc on the rest that is possible to estimate based upon states. 
- Will try to calculate ungrouped

<br/>

## Solution history
- Sept 2023: Moved grouped consumption to separate yaml. Improved card, better overview of timer, improved solution documentation
- Februaryt 2023: Initial setup  