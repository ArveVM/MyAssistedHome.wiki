### Why  
- Overview of battery-status on sensors

<br/>

Focus so far have been on: 
- create overview,, without having to configure much for each new sensor added

<br/>

### Credits/inspiration:
- HA community forum-posts on battery/auto-entities

<br/>

### Requirements/install tips/troubleshooting:
<details>
  <summary> Click to unfold list of booring requirements, tips etc </summary>

  ### [How to copy/install one of my solutions](https://github.com/ArveVM/MyAssistedHome/wiki/2.1-HA-base-configuration#how-to-copyinstall-one-of-my-solutions)
  <br/>

  ### Functionality used (other than what is builtin in my version of HA):
  - HACS: Lovelace-Mushroom card-package
  - HACS: browser mod - for popup-functionality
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
- Make sure the sensors you want to monitor follow naming standard - so they get picked up by the criterias of the card
- Battery-status chip+card (see below)
  - Section for most critical sensors first
  - Then list of all sensors within scope (ordered by lowest state of charge)
  - link to github-wiki for further documentation

<br/>

| Card/chip preview |        Card      |    Config      |    Use case(s)    |
| ----------------- | ---------------- |--------------- |------------------ |
|  <img width="100" src="https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/adguard_chip_disabled.png"> | [adguard_chip.yaml](https://github.com/ArveVM/MyAssistedHome/blob/cf0de17ac859307839b2e6dc53f9c2f600baf11a/dashboard/sol_cards/adguard_chip.yaml)  |   Mushroom chip, red if filtering is off | Add to dashboard(s) as entry point for solution <br/> Easy view of filter status |
|  <img width="1200" src="https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/adguard_card_compact.png"> |[adguard_card.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/solutions/adguard_card.yaml)|- [adguard.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/packages/solutions/adguard.yaml) <br /> - Adguard-integration configured in GUI <br /> - AdGuard Docker configured on unRaid |Turn 'Protection' on/off <br/> Turn 'Filtering' on/off <br/> Pause 'Filtering' for timespan set in settings (expand line with timer to adjust pause-setting <br/> Link to Solution documentation|

<br/>

## Improvements planned/project queue:
- Create warning/alert?  group sensors in who is critical, and among them a template sensor if low battery status?

<br/>

## Solution history
- Sept 2023: Improved card, improved solution documentation
- May 2023: Initial setup  
