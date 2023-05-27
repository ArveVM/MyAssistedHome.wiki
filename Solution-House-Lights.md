                                               ArveVM, May.2023
# my House Lights

<br />

## Intro:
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
  
  #### Functionality required (other than what is builtin in my version of HA):
  - HACS: blabla
  - Browser mod for popup
  - yaml-dashboard for use of of !include  :)

  #### Optional:
  - Dashboard:
    * yaml-dashboard (but you can copy dashboard-code to UI-dashboard/card 
  
  <br />
 
  #### To install you should:
  - first set up packages/solutions as specified elsewhere in my brilliant documentation. 
  - then copy the 'solutions.yaml'-file specified below into a folder where it will be loaded as part of packages at next restart
  - copy and insert code for card whereever suitable for your installation
  - redo/change to your naming standards  :)
  
  <br />
  
  #### template-editor test-code:
  nah,,
  
  <br />

  #### Other info:
  nah,,
  
  
</details>

<br />
<br />

## How it works (for me):
- Showing a chip with light on/ total lights - and when click - a popup with sorted lights appear

<br />
<br />

### all lights count - chip
|Card preview | Card |Config  |
| --------| ------------ |----- |
|<img width="31" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/1ecbc607-1508-4424-afd6-140fde7512f5"> |[house_light_chip.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/avm_yaml/dashboard/area/house_light_chip.yaml) | [house.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/avm_yaml/packages/solutions/areas/house.yaml)|

### all lights count - card
|Card preview | Card |Config  |
| --------| ------------ |----- |
|<img width="263" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/672b2136-535f-4cb3-a412-60b034d27f7c"> |[house_light_card.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/avm_yaml/dashboard/area/house_light_card.yaml) | [house.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/avm_yaml/packages/solutions/areas/house.yaml)|


<br />
<br />

## improvements planned/project queue:
- Need to coordinate with "home/away"-mode and automate booring stuff
- complete the renaming of entities,, this looks crap :(