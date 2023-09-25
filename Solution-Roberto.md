### Why  
- Wanted some control over 'dumb' robotic lawn-mover,,

<br/>

Focus so far have been on: 
- Cam to visualize lawn/charging station, power-plug to get some indications of status, chip/card

<br/>

### Credits/inspiration:
- Erlend Sellie  - get link to his tips

<br/>

### Requirements/install tips/troubleshooting:
<details>
  <summary> Click to unfold list of booring requirements, tips etc </summary>

  ### [How to copy/install one of my solutions](https://github.com/ArveVM/MyAssistedHome/wiki/2.1-HA-base-configuration#how-to-copyinstall-one-of-my-solutions)
  <br/>

  ### Functionality used (other than what is builtin in my version of HA):
  - Frigate, camera on charging-station/lawn
  - HACS: Lovelace-Mushroom card-package
  - HACS: browser mod - for popup-functionality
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
- Cameara pointed to charging-station. 
- Smart-plug on charger, see how much power is consumed
  - template sensor to create status from current consumption
  - alert when cutting for +90min (means stuck somewhere and need assistance)
- Card (see below)
  - se stats for blockages etc
  - link to github-wiki for further documentation

<br/>

| Card/chip preview |        Card      |    Config      |    Use case(s)    |
| ----------------- | ---------------- |--------------- |------------------ |
|  <img width="100" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/6e721436-d4d7-4ecc-b06d-6d3db36679ba"> | [roberto_chip.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/roberto_chip.yaml)  |   Mushroom chip, green if charging  | Add to dashboard(s) as entry point for solution <br/> Easy view of filter status |
|  <img width="800" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/ad6edb0f-342f-412e-b5a9-7d10fb221a89"> | [roberto_card.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/roberto_card.yaml) |- [roberto.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/packages/solutions/roberto.yaml) | Show status <br/> Link to Solution documentation|

<br/>

## Improvements planned/project queue:
- n/a

<br/>

## Solution history
- Sept 2023: First setup, setup cam and power-plug, solution documentation
