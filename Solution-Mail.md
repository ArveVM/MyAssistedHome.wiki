### Why  
- Just because we can,, get some indicator of which days the postman is actually bringing post (every other day, shifting bi-weekly and according to holidays)

Focus so far have been on: 
- sensor and simple chip/card to display

<br/>

### Credits/inspiration:
- Ronny Rusten, pretty close to 100% adoptation of his chip/cards :) https://github.com/RonnyRusten
- Daniel Christensen, https://github.com/BobTheShoplifter

<br/>

### Requirements/install tips/troubleshooting:
<details>
  <summary> Click to unfold list of booring requirements, tips etc </summary>

  ### [How to copy/install one of my solutions](https://github.com/ArveVM/MyAssistedHome/wiki/2.1-HA-base-configuration#how-to-copyinstall-one-of-my-solutions)
  <br />

  ### Functionality used (other than what is builtin in my version of HA):
  - HACS: [Homeassistant-Posten](https://github.com/BobTheShoplifter/HomeAssistant-Posten)
  - HACS: browser mod - for popup-functionality
  - HACS: Lovelace-Mushroom card-package
  - [YAML-dashboard](https://github.com/ArveVM/MyAssistedHome/wiki/2.2-HA-Presentation#both-gui-and-yaml-dashboard) - easy share config, can use !include and re-use cards
    - as an option you can copy dashboard-config to UI-dashboard/card - but not if !include is used,,

  <br />
 
  #### template-editor test-code:
  n/a

  ## Legacy-solution(s):

  ### Old rest sensor from ThomasH:
  did exechange postCode=9999 for my real postCode,, but then Posten changed their API, and I started using Bob's integration

  ```
  sensor:
    - platform: rest
      name: PostenDeliveryDays
      resource: https://www.posten.no/levering-av-post/_/component/main/1/leftRegion/1?postCode=9999
      headers:
        x-requested-with: XMLHttpRequest
      scan_interval: 57600
      value_template: "{{ value_json.nextDeliveryDays }}"
  ```
  ---

</details>

<br/>

## How it works (for me):
- HACS-integration; [Homeassistant-Posten](https://github.com/BobTheShoplifter/HomeAssistant-Posten)
  - Configure to fetch data for your home-adress
- Card-Chip, green color and icon the day of mail-delivery.
- Card with days ahead with post-delivery showing

<br/>

| Card/chip preview |        Card      |    Config      |    Use case(s)    |
| ----------------- | ---------------- |--------------- |------------------ |
|  <img width="100" src="https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/mail_chip.png"> | [mail_chip.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/mail_chip.yaml)  |   Mushroom chip, gren if mail-day <br/> Click to show mail-card | Add to dashboard(s) as entry point for solution <br/> Easy view of mailday-status |
|  <img width="1000" src="https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/mail_card.png"> | [mail_card.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/mail_card.yaml)  | n/a | Card to show next mail days |

<br/>

## Improvements planned/project queue:
- n/a

<br/>

## Solution history
- Aug 2023: Improved card, better overview of timer, improved solution documentation
- May 2023: Initial setup