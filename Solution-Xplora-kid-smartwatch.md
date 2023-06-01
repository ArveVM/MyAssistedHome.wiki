### Why  
- Wanted to integrate the Xplora-watch to HA, so I don't have to use the dreadful Xplora-app
https://xplora.no/

Focus so far have been on: 
- Presence, safezone or not
- Map
- Battery-status

### Credits/inspiration:
- add names/links

### Requirements/install tips:
<details>
  <summary> Click to unfold list of booring requirements, tips etc </summary>
  
  #### Functionality required (other than what is builtin in my version of HA):
  - HACS: Xplora-watch https://github.com/Ludy87/xplora_watch
  - Browser mod for popup
  - HACS tabbed-card
  - yaml-dashboard for use of of !include  :)

  #### Optional:
  - Dashboard:
    * yaml-dashboard (but you can copy dashboard-code to UI-dashboard/card 
  
  <br />
 
  #### To install you should:
  - copy and insert code for card whereever suitable for your installation
  - add watch (select sensors)      parent account (phone number+pwd) used to connect the integration to explora-cloud
  - rename friendly name - with =name after the loooong ID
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
- Initial setup:
  - Add integration
  - create dashboard based upon sensors from integration.



### KidL Xplora
|Card preview | Card |Config  |
| --------| ------------ |----- |
|<img width="267" alt="image" src="https://user-images.githubusercontent.com/96014323/213894001-746ff150-d97b-44ce-b7d4-06a3b5f9f83e.png"> |[HAstats_yaml_lines_card](https://github.com/ArveVM/MyAssistedHome/tree/master/avm_yaml/dashboard/solutions/hastats_yaml_lines_card.yaml) |


<br />
<br />

## Improvements planned/project queue and history:
- no improvements planned  

<details>
  <summary> Solution history </summary>
  
  ### Implementation/creation:
  - Implemented in des 2022,, - May 2023

  ### Improvement:
  - June 2023:
    * yaml-dashboard (but you can copy dashboard-code to UI-dashboard/card 
   
</details>