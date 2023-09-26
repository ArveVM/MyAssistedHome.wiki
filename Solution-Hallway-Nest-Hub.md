### Why  
- Enable casting and re-casting to nest hub in our hallway

<br/>

Focus so far have been on: 
- Create auto-, simple dash and automation to re-cast at startup, Google upgrades etc.

<br/>

### Credits/inspiration:
- Thomas H - for guiding into local cast with CATT ++
- https://community.home-assistant.io/t/google-nest-hub-as-dashboard-with-dashcast-add-on/460217

<br/>

### Requirements/install tips/troubleshooting:
<details>
  <summary> Click to unfold list of booring requirements, tips etc </summary>

  ### [How to copy/install one of my solutions](https://github.com/ArveVM/MyAssistedHome/wiki/2.1-HA-base-configuration#how-to-copyinstall-one-of-my-solutions)
  <br/>

  ### Functionality used (other than what is builtin in my version of HA):
  - [[Int CATT]]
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
- CATT for local casting
- input-boolean to set auto on/off
- Automation to start cast at startup and restart NestHub (if Auto=ON)
- Card (see below)
  - use card to toggle on/off as needed  
  - link to github-wiki for further documentation

<br/>

| Card/chip preview |        Card      |    Config      |    Use case(s)    |
| ----------------- | ---------------- |--------------- |------------------ |
|  <img width="100" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/f05d15ca-080d-42c3-a3e9-d4c46b2bb1ef"> | [hallway_nest_hub_chipcard.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/area_cards/hallway_nest_hub_chipcard.yaml)  |   Mushroom chip, red if filtering is off | Add to dashboard(s) as entry point for solution <br/> Easy view of filter status |
|  <img width="800" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/bdd544a4-8b5b-4a28-9719-197af3b7b1a3"> |[hallway_nest_hub_chipcard.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/area_cards/hallway_nest_hub_chipcard.yaml) |  [hallway_nest_hub.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/packages/solutions/areas/hallway_nest_hub.yaml) <br /> [[Int CATT]] |Turn Casting on/off <br/> Show casting status <br/> Link to Solution documentation|

<br/>

## Improvements planned/project queue:
- n/a

<br/>

## Solution history
- Sept 2023: improved solution documentation
- May 2023: Initial setup  
