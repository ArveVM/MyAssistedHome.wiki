                                               ArveVM, May.2023

# Guest wifi presentation

<br />

## Intro:
### Why  
- Present guest-wifi code to visitors, enable easy logon to wifi

Focus so far have been on: 
- create guest-wifi, enable sharing on HA-dashboard

### Credits/inspiration:
- mrKim for simple solution to share in HA
- Crosstalk solution for guides on setup guest-wifi 

### Requirements/install tips:
<details>
  <summary> Click to unfold list of booring requirements, tips etc </summary>
  
  #### Functionality required (other than what is builtin in my version of HA):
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
- Initial setup:
  - Setup guest wifi on your router
  - Log on to guest wifi on your phone, and get to the "show wifi QR-code"
  - Save the screenshot in the local image folder in HA (/www/images for me)
  - then made chip just so show wifi-icon to add to different dashboards. Click on chip show popup with wifi card that holds QR-code and the wifi name/pwd

<br />
<br />

### Show guest wifi-code
|Card/chip preview | Dashboard-conf | Config  |
| --------| ------------ |----- |
| <img width="30" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/23c9bc34-f953-40cc-ae5b-6af03d574e1d"> |[guest_wifi_chip](https://github.com/ArveVM/MyAssistedHome/blob/master/avm_yaml/dashboard/solutions/guest_wifi_chip.yaml) | n/a|
|<img width="200" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/2fbb990a-4a64-4888-9971-a5ce2690fd02">|[guest_wifi_card](https://github.com/ArveVM/MyAssistedHome/blob/master/avm_yaml/dashboard/solutions/guest_wifi_card.yaml) | Only config in Router|


<br />
<br />

## improvements planned/project queue:
- next level might be to adopt some youtubers auto-change password-scripts, so that UDMP is changing guest password every day, and create/upload new picture for the logon-card,, but that is really far down the project queue :)