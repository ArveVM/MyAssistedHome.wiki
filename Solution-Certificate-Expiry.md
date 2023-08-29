### Why  
- Monitor when SSL-certificates expire,, give overview and warning

<br/>

Focus so far have been on: 
- Simple presentation on dashboard,, will implement alert

<br/>

### Credits/inspiration:
- add names/links

<br/>

### Requirements/install tips/troubleshooting:
<details>
  <summary> Click to unfold list of booring requirements, tips etc </summary>

  ### [How to copy/install one of my solutions](https://github.com/ArveVM/MyAssistedHome/wiki/2.1-HA-base-configuration#how-to-copyinstall-one-of-my-solutions)
  <br/>

  ### Functionality used (other than what is builtin in my version of HA):
  - Adguard Docker (or add-on in HAOS/supervised)
  - [Adguard-integration](https://www.home-assistant.io/integrations/adguard/)
  - HACS: Lovelace-Mushroom card-package
  - HACS: browser mod - for popup-functionality
  - HACS: custom:multiple-entity-row
  - HACS: custom:fold-entity-row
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
|  <img width="100" src="https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/adguard_chip_disabled.png"> | [adguard_chip.yaml](https://github.com/ArveVM/MyAssistedHome/blob/cf0de17ac859307839b2e6dc53f9c2f600baf11a/dashboard/sol_cards/adguard_chip.yaml)  |   Mushroom chip, red if filtering is off | Add to dashboard(s) as entry point for solution <br/> Easy view of filter status |
|  <img width="1200" src="https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/adguard_card_compact.png"> |[adguard_card.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/solutions/adguard_card.yaml)|- [adguard.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/packages/solutions/adguard.yaml) <br /> - Adguard-integration configured in GUI <br /> - AdGuard Docker configured on unRaid |Turn 'Protection' on/off <br/> Turn 'Filtering' on/off <br/> Pause 'Filtering' for timespan set in settings (expand line with timer to adjust pause-setting |
|  <img width="1200" src="https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/adguard_card_unfolded.png"> | | adguard_card.yaml unfolded |

<br/>

## Improvements planned/project queue:
- implement alert to warn if less then a month left

<br/>

## Solution history
- Aug 2023: Improved card, better overview of timer, improved solution documentation
- June 2023: Initial setup  
