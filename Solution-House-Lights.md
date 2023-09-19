### Why  
- Collect usage of lights into one "packcage"
- lights are defined and controlled pr area as primary function, but this allows a central view and control
  - adding area-light-groups into one group to count/control lights

Focus so far have been on: 
- get simple count and enable view/tick off

### Credits/inspiration:
- [communities.homeassistant](https://community.home-assistant.io/) - many interresting posts that I've taken bits and pieces from

### Requirements/install tips:
<details>
  <summary> Click to unfold list of booring requirements, tips etc </summary>
  
  ### [How to copy/install one of my solutions](https://github.com/ArveVM/MyAssistedHome/wiki/2.1-HA-base-configuration#how-to-copyinstall-one-of-my-solutions)
  <br/>

  #### Functionality required (other than what is builtin in my version of HA):
  - Browser mod for popup
  - yaml-dashboard for use of of !include  :)
  - [Packages-folder](https://github.com/ArveVM/MyAssistedHome/wiki/2.1-HA-base-configuration#packages-core-structure), to copy entire yaml-config in one file
  - [YAML-dashboard](https://github.com/ArveVM/MyAssistedHome/wiki/2.2-HA-Presentation#both-gui-and-yaml-dashboard) - easy share config, can use !include and re-use cards
    - as an option you can copy dashboard-config to UI-dashboard/card - but not if !include is used,,
  
  <br />
  
  #### template-editor test-code:
  n/a
  
  ---
  
</details>

<br/>

## How it works (for me):
- Lights added to light-group (and sub-groups), so one control what is counted and not
- Showing a chip with light on/ total lights - and when click - a popup with sorted lights appear

<br />

| Card/chip preview |        Card      |    Config      |    Use case(s)    |
| ----------------- | ---------------- |--------------- |------------------ |
|<img width="31" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/1ecbc607-1508-4424-afd6-140fde7512f5"> |[house_light_chip.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/area_cards/house_light_chip.yaml) | [house.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/packages/solutions/areas/house.yaml)| View number of lights vs lights on <br/> Click to show pop-up with overview of lights | 
|<img width="263" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/672b2136-535f-4cb3-a412-60b034d27f7c"> |[house_light_card.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/area_cards/house_light_card.yaml) | [house.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/packages/solutions/areas/house.yaml)| List lights on <br/> List lights off <br/> List lights Unavailable |

<br/>

## Improvements planned/project queue
- Need to coordinate with "home/away"-mode and automate booring stuff
- complete the renaming of entities,, this looks crap :(

<br/>

## Solution history
- Sept 2023: Improved card, improved solution documentation
- May 2023: Initial setup 