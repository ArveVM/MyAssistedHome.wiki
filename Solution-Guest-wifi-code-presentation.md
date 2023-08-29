### Why  
- Present guest-wifi code to visitors, enable easy logon to wifi

Focus so far have been on: 
- create guest-wifi, enable sharing on HA-dashboard

<br/>

### Credits/inspiration:
- mrKim for simple solution to share in HA
- Crosstalk solution for guides on setup guest-wifi 

<br/>

### Requirements/install tips/troubleshooting:
<details>
  <summary> Click to unfold list of booring requirements, tips etc </summary>

  ### [How to copy/install one of my solutions](https://github.com/ArveVM/MyAssistedHome/wiki/2.1-HA-base-configuration#how-to-copyinstall-one-of-my-solutions)
  <br/>

  ### Functionality used (other than what is builtin in my version of HA):
  - HACS: browser mod - for popup-functionality
  - [YAML-dashboard](https://github.com/ArveVM/MyAssistedHome/wiki/2.2-HA-Presentation#both-gui-and-yaml-dashboard) - easy share config, can use !include and re-use cards
  <br />
 

  ### Functionality used (other than what is builtin in my version of HA):
  - HACS: Lovelace-Mushroom card-package
  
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
    - or use https://www.qr-code-generator.com/solutions/wifi-qr-code/ to generate the QR-code
  - Save the screenshot in the local image folder in HA (/www/images for me)
  - then made chip just so show wifi-icon to add to different dashboards. Click on chip show popup with wifi card that holds QR-code and the wifi name/pwd

<br/>

| Card/chip preview |        Card      |    Config      |    Use case(s)    |
| ----------------- | ---------------- |--------------- |------------------ |
| <img width="100" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/23c9bc34-f953-40cc-ae5b-6af03d574e1d"> |[guest_wifi_chip](https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/guest_wifi_chip.yaml) | n/a |  Mushroom chip | Add to dashboard(s) as entry point for solution |
|<img width="400" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/2fbb990a-4a64-4888-9971-a5ce2690fd02">|[guest_wifi_card](https://github.com/ArveVM/MyAssistedHome/blob/master/avm_yaml/dashboard/sol_cards/guest_wifi_card.yaml) | Only config in Router|

<br/>

## Improvements planned/project queue:
- next level might be to adopt some youtubers auto-change password-scripts, so that UDMP is changing guest password every day, and create/upload new picture for the logon-card,, but that is really far down the project queue :)
- or implement new picture-entity and integration to unifi-controller somehow

<br/>

## Solution history
- Aug 2023: Improved card, better overview of timer, improved solution documentation
- May 2023: Initial setup 