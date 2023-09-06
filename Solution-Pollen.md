### Why  
- Get overview of current status for different types of pollen in my region

<br/>

Focus so far have been on: 
- proof of concept,, government has stopped reporting so will have to catch up at spring-time

<br/>

### Credits/inspiration:
- Thomas, created sample sensor

<br/>

### Requirements/install tips/troubleshooting:
<details>
  <summary> Click to unfold list of booring requirements, tips etc </summary>

  ### [How to copy/install one of my solutions](https://github.com/ArveVM/MyAssistedHome/wiki/2.1-HA-base-configuration#how-to-copyinstall-one-of-my-solutions)
  <br/>

  ### Functionality used (other than what is builtin in my version of HA):
  - Scrape-integration,, gather data from local pollen-website https://pollenvarsel.naaf.no/charts/forecast 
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
- Scrape sensor:  sensor.pollen_bjork
- Pollen card (see below)
  - use card blabla
  - se stats 
  - link to github-wiki for further documentation

<br/>

| Card/chip preview |        Card      |    Config      |    Use case(s)    |
| ----------------- | ---------------- |--------------- |------------------ |
|  insert screenshot | [pollen_chip.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/pollen_chip.yaml)  |   Mushroom chip, red if filtering is off | Add to dashboard(s) as entry point for solution <br/> Easy view of filter status |
|  insert screeenshot |[pollen_card.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/pollen_card.yaml)|- [pollen.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/packages/solutions/pollen.yaml) <br /> - Scrape-integration configured in GUI <br /> - |Turn 'Protection' on/off <br/> Turn 'Filtering' on/off <br/> Pause 'Filtering' for timespan set in settings (expand line with timer to adjust pause-setting <br/> Link to Solution documentation|

<br/>

## Improvements planned/project queue:
- When reporting starts,, must update with more sensors

<br/>

## Solution history
- Aug 2023: proof of concept, created one sensor