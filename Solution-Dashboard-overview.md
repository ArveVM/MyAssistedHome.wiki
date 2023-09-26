### Why  
- Need an overview of dashboards and a simple way to navigate to them when sidebar is hidden

<br/>

Focus so far have been on: 
- Chip to load popup with overview of Dashboards and some of their selected views

<br/>

### Credits/inspiration:
- nah,, this one is all my own ;)

<br/>

### Requirements/install tips/troubleshooting:
<details>
  <summary> Click to unfold list of booring requirements, tips etc </summary>

  ### [How to copy/install one of my solutions](https://github.com/ArveVM/MyAssistedHome/wiki/2.1-HA-base-configuration#how-to-copyinstall-one-of-my-solutions)
  <br/>

  ### Functionality used (other than what is builtin in my version of HA):
  - [Lovelace.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/packages/integrations/lovelace.yaml) - defined for yaml-dashboards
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
- setup with both GUI and yaml-dashboards
- Dahsboard chip-card (see below)
  - use chip to get to card, navigate to selected dash/view
  - link to github-wiki for further documentation

<br/>

| Card/chip preview |        Card      |    Config      |    Use case(s)    |
| ----------------- | ---------------- |--------------- |------------------ |
|  <img width="100" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/0030cc95-72ba-4c4d-a912-8282f8e79a94"> | [dashboard_chipcard.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/dashboard_chipcard.yaml)  |   Mushroom chip | Add to dashboard(s) as entry point for solution |
|  <img width="800" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/b0a0a4f6-d696-4fe0-aeee-fa837d6f91d1"> |dashboard_chipcard expanded | n/a | Click to navigate to dashboard/views <br/> Link to Solution documentation|

<br/>

## Improvements planned/project queue:
- n/a

<br/>

## Solution history
- Aug 2023: Initial setup  