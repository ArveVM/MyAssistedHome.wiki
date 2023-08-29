                              
# Posten

<br />

## Intro:
### Why  
- Just because we can,, get some indicator of which days the postman is actually bringing post (every other day, shifting bi-weekly and according to holidays)

Focus so far have been on: 
- sensor and simple chip/card to display

### Credits/inspiration:
- Ronny Rusten, pretty close to 100% adoptation of his chip/cards :) https://github.com/RonnyRusten
- Daniel Christensen, https://github.com/BobTheShoplifter

### Requirements/install tips:
<details>
  <summary> Click to unfold list of booring requirements, tips etc </summary>
  
  #### Functionality required (other than what is builtin in my version of HA):
  - HACS: [Når kommer Posten](https://github.com/BobTheShoplifter/HomeAssistant-Posten)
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
- Chip with green color and icon the day of mail-delivery.
- Click chip and popup with days ahead with post-delivery show

<br />
<br />

### Når kommer Posten - chip
|Card preview | Card |Config  |
| --------| ------------ |----- |
|<img width="30" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/ec3c1dce-d37c-4871-91ea-e77712748801"> |[mail_chip.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/avm_yaml/dashboard/solutions/mail_chip.yaml) | N/A,, UI-config of 'Når kommer posten'|


### Når kommer Posten - card
|Card preview | Card |Config  |
| --------| ------------ |----- |
|<img width="200" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/daf53248-4be2-4e1e-9cee-2da12911a54e">|[mail_card.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/avm_yaml/dashboard/solutions/mail_card.yaml) | N/A,, UI-config of 'Når kommer posten'|

<br />
<br />

## improvements planned/project queue:
- blabla

<br />
<br />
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


| Card/chip preview |        Card      |    Config      |    Use case(s)    |
| ----------------- | ---------------- |--------------- |------------------ |
|  <img width="100" src="https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/mail_chip"> | [mail_chip.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/mail_chip.yaml)  |   Mushroom chip, gren if mail-day <br/> Click to show mail-card | Add to dashboard(s) as entry point for solution <br/> Easy view of mailday-status |
|  <img width="1200" src="https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/mail_card"> | [mail_card.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/mail_card.yaml)  |   Card to show next mail days | Add to dashboard(s) as entry point for solution <br/> Easy view of mailday-status |


<br/>

## Improvements planned/project queue:
- n/a

<br />

## Solution history
- Aug 2023: Improved card, better overview of timer, improved solution documentation
- May 2023: Initial setup