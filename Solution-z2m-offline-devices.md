### Why  
- Enable overview and warning when devices are offline

<br/>

Focus so far have been on: 
- clarify what has been priority

<br/>

### Credits/inspiration:
- [jarrah, HA-community](https://community.home-assistant.io/t/offline-detection-for-z2m-devices-with-last-seen/310138/56)

<br/>

### Requirements/install tips/troubleshooting:
<details>
  <summary> Click to unfold list of booring requirements, tips etc </summary>

  ### [How to copy/install one of my solutions](https://github.com/ArveVM/MyAssistedHome/wiki/2.1-HA-base-configuration#how-to-copyinstall-one-of-my-solutions)
  <br/>

  ### Functionality used (other than what is builtin in my version of HA):
  - HACS: Lovelace-Mushroom card-package
  - HACS: browser mod - for popup-functionality
  - [Packages-folder](https://github.com/ArveVM/MyAssistedHome/wiki/2.1-HA-base-configuration#packages-core-structure), to copy entire yaml-config in one file
  - [YAML-dashboard](https://github.com/ArveVM/MyAssistedHome/wiki/2.2-HA-Presentation#both-gui-and-yaml-dashboard) - easy share config, can use !include and re-use cards
    - as an option you can copy dashboard-config to UI-dashboard/card - but not if !include is used,,

  <br/>
 
  #### template-editor test-code:
  Just pick the template-code out of the sensors,,,

  ---

</details>

<br/>

## How it works (for me):
- Z2m configured with "last_seen" and "Home Assistant legacy entity attributes"
- on devices I want to monitor, Last_seen sensor is enabled (in HA)
- Yaml with template-sensor counting number of devices not seen since X time
    Automation to warn
- Chip/card (see below)
  - chip to se stats numbers unavailable, navigate to card
  - use card to see list of devices
    - link to z2m-interface
    - link to github-wiki for further documentation

<br/>

| Card/chip preview |        Card      |    Config      |    Use case(s)    |
| ----------------- | ---------------- |--------------- |------------------ |
|  <img width="100" src="https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/adguard_chip_disabled.png"> | [adguard_chip.yaml](https://github.com/ArveVM/MyAssistedHome/blob/cf0de17ac859307839b2e6dc53f9c2f600baf11a/dashboard/sol_cards/adguard_chip.yaml)  |   Mushroom chip, red if filtering is off | Add to dashboard(s) as entry point for solution <br/> Easy view of filter status |
|  <img width="1200" src="https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/adguard_card_compact.png"> |[adguard_card.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/solutions/adguard_card.yaml)|- [adguard.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/packages/solutions/adguard.yaml) <br /> - Adguard-integration configured in GUI <br /> - AdGuard Docker configured on unRaid |Turn 'Protection' on/off <br/> Turn 'Filtering' on/off <br/> Pause 'Filtering' for timespan set in settings (expand line with timer to adjust pause-setting <br/> Link to Solution documentation|

<br/>

## Improvements planned/project queue:
- n/a

<br/>

## Solution history
- Aug 2023: Improved card, better overview of timer, improved solution documentation
- May 2023: Initial setup  
