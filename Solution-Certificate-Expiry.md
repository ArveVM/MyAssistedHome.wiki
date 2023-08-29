### Why  
- Monitor when SSL-certificates expire,, give overview and warning

<br/>

Focus so far have been on: 
- Simple presentation on dashboard,, will implement alert

<br/>

### Credits/inspiration:
- Thomas, both forh setup external access/certificates, and for the intro to the integration to monitor ;)

<br/>

### Requirements/install tips/troubleshooting:
<details>
  <summary> Click to unfold list of booring requirements, tips etc </summary>

  ### [How to copy/install one of my solutions](https://github.com/ArveVM/MyAssistedHome/wiki/2.1-HA-base-configuration#how-to-copyinstall-one-of-my-solutions)
  <br/>

  ### Functionality used (other than what is builtin in my version of HA):
  - Certificate expiry - integration
  - HACS: Lovelace-Mushroom card-package
  - HACS: browser mod - for popup-functionality
  - HACS: custom:auto-entities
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
- Certificate Expiry integration in HA
  - setup towards external certificates - name each entry something "Cert Expiry ...."  - that way they will be added to card
- Cert Expiry chip/card (see below)
  - color-waring on chip
  - se stats for blockages etc
  - link to github-wiki for further documentation

<br/>

| Card/chip preview |        Card      |    Config      |    Use case(s)    |
| ----------------- | ---------------- |--------------- |------------------ |
|  <img width="100" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/e19bd53c-a137-451e-8883-00b4138695c0"> | [cert_expiry_chip.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/cert_expiry_chip.yaml)  |   Mushroom chip | Add to dashboard(s) as entry point for solution | 
| <img width="1200" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/0304fcac-fa8a-4898-aa1e-7a7640c5ee2c"> | [cert_expiry_card.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/cert_expiry_card.yaml)|Cert-expiry-integration configured in GUI | - View list of certificates sorted by the one first to expire <br/> - Link to Solution documentation|

<br/>

## Improvements planned/project queue:
- implement alert to warn if less then a month left
- implement colour codes on chip
- add link/navigation to integration in card ??

<br/>

## Solution history
- Aug 2023: Improved card, better overview of timer, improved solution documentation
- June 2023: Initial setup  
