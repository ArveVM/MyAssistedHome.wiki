### Why??  
Start of collecting repeatig tasks with warnings and alert. Kid S is a bit irregular in thimes of "now we need to change". 
So this Solution is enabling:
- logg date when last changed
- calculation of time to change
- card which show how long time until next due-date
- toggle to verify changed  (will reset timer and task set to done)
- a few settings are nessesary:
  - setting for how long between changes
  - setting for creating todo or not   (prereq is the ToDo-Solution) 
  - setting for how far ahead of due-date todo-task should be created
  - setting for creating alert if overdue



### Credits/inspiration:
- Remi theawsomegarage, Facebook-group; Home Assistant


### Requirements/install tips/troubleshooting:
<details>
  <summary> Click to unfold list of booring requirements, tips etc </summary>

  ### [How to copy/install one of my solutions](https://github.com/ArveVM/MyAssistedHome/wiki/2.1-HA-base-configuration#how-to-copyinstall-one-of-my-solutions)
  <br />

  ### Functionality used (other than what is builtin in my version of HA):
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



## Solution-Yaml:
[kids_linen.yaml](kids_linen.yaml)
- input-booleans, -datetimes, -numbers and template sensor
- automation to turn on todo when limit is reached
- automation to reset date when todo is completed



## Dashboard(s):
Normal usage through the ToDo-solution,, with a chip that indicates there are tasks todo.
<img width="31" alt="image" src="https://user-images.githubusercontent.com/96014323/201039131-ed88de20-0a06-4af2-9f71-80f726025204.png">

click the chip, and you will get the todo-list,, which you can "tick off" when comleted (and they will disappear)

<img width="220" alt="image" src="https://user-images.githubusercontent.com/96014323/201039409-f4dd73f1-7875-4c3f-b0fd-65c2f8bff4f9.png">


---

Settings:
[Card Kid S linen](https://github.com/ArveVM/HomeAssistantConfig4/blob/master/avm_yaml/dashboard/cards/kids_linen.yaml)

<img width="260" alt="image" src="https://user-images.githubusercontent.com/96014323/201038585-95717b70-9814-4c52-b4c7-455594875438.png">

---
Dropdown1 - complete task (same as from todo-list):

<img width="262" alt="image" src="https://user-images.githubusercontent.com/96014323/201038747-e2a58756-64c7-4670-9d53-4ba393039469.png">

---
Dropdown2 - change settings:

<img width="261" alt="image" src="https://user-images.githubusercontent.com/96014323/201038979-085aa7b6-02b2-424f-b2d5-990678c6c677.png">

---



<br/>

## How it works (for me):
- .yaml file with config for automation/reset etc
- Chip/Card (see below)
  - view how long til change is due
  - use card to toggle changed linen
  - configure settings (days, alerts/warnings on/off)
  - link to github-wiki for further documentation

<br />

| Card/chip preview |        Card      |    Config      |    Use case(s)    |
| ----------------- | ---------------- |--------------- |------------------ |
|  <img width="100" src="https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/adguard_chip_disabled.png"> | [adguard_chip.yaml](https://github.com/ArveVM/MyAssistedHome/blob/cf0de17ac859307839b2e6dc53f9c2f600baf11a/dashboard/sol_cards/adguard_chip.yaml)  |   Mushroom chip, red if filtering is off | Add to dashboard(s) as entry point for solution <br/> Easy view of filter status |
|  <img width="1200" src="https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/adguard_card_compact.png"> |[adguard_card.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/solutions/adguard_card.yaml)|- [adguard.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/packages/solutions/adguard.yaml) <br /> - Adguard-integration configured in GUI <br /> - AdGuard Docker configured on unRaid |Turn 'Protection' on/off <br/> Turn 'Filtering' on/off <br/> Pause 'Filtering' for timespan set in settings (expand line with timer to adjust pause-setting |
|  <img width="1200" src="https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/adguard_card_unfolded.png"> | | adguard_card.yaml unfolded |

<br />

## Improvements planned/project queue:
# project queue - improvements planned:
- fix alert side of things
- node anchors and general prefix-text (hastely pulished as input to Remi :) )
- quality check on prereq,, change to new std for folded-prereqs

<br />

## Solution history
- Aug 2023: Improved card, better overview of timer, improved solution documentation
- Nov 2022: Initial setup  

