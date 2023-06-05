                                              ArveVM, May.2023
# MinRenovasjon

<br />

## Intro:
### Why  
- Had a couple of attempts on garbage collection,, which did not fulfill requirements:
  - Need to have chip to warn if garbage today, tomorrow or how many days (easy-peasy)
  - Need structured overview of next dates for collection - - no good solution until now ;)

Focus so far have been on: 
- Easy overview, short term in chip, medium/long.-term in popup.-calendar
- testing out different "Min Renovasjon integrations"
  - first one: https://github.com/Danielhiversen/home_assistant_min_renovasjon     - great at first, but did not update when changed fractions,, and used single sensors
  - second one: https://github.com/eyesoft/home_assistant_min_renovasjon     - great improvement, better setup/guidance to adresses etc, but uses single sensors pr garbage-type
  - This One;  https://github.com/giaever-online-iot/hacs-home-assistant-minrenovasjon       - a different take, puts all future vaste-dates into a local HA-calendar,, so it can be both viewed as a calendar, and calculate days until next etc.

### Credits/inspiration:
- Ronny Rusten, copy concept of chip/count days
- https://github.com/giaever-online-iot   - creator of MinRenovasjon - Home Assistant integration (HACS)
- [Petro](https://community.home-assistant.io/u/petro) from HA-community for "days until event in calendar-template"

### Requirements/install tips:
<details>
  <summary> Click to unfold list of booring requirements, tips etc </summary>
  
  #### Functionality required (other than what is builtin in my version of HA):
  - HACS: Atomic-calendar-revive
  - HACS: Mushroom cards
  - HACS: https://github.com/giaever-online-iot/hacs-home-assistant-minrenovasjon
  - Browser mod for popup
  - yaml-dashboard for use of of !include  :)

  #### Optional:
  - Dashboard:
    * yaml-dashboard (but you can copy dashboard-code to UI-dashboard/card 
  
  <br />
 
  #### To install you should:
  - Install HACS-integration, setup according to developers guide
  - I've 'anonymized' the calendar name and sensors, so I can share screen at workshops and code here at GitHub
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
- Integration is set up to get data from MinRenovasjon-app to a calendar
  - in the integration it is defined which types of garbage is added to my garbage-calendar, you need to pick them in the GUI-config
- Then I've got a chip showing Orange the day before collection, and red the day of collection, else it is grey (OK)
  - click the chip, and you get a popup with the calendar-entries for the next 100 days

<br />
<br />


### MinRenovasjon
|Card preview | Card |Config  |
| --------| ------------ |----- |
| <img width="40" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/19a79c7d-7ab2-40a1-8a0e-a0b89bf331e5">|[MinRenovasjon_chip](https://github.com/ArveVM/MyAssistedHome/blob/master/avm_yaml/dashboard/solutions/minrenovasjon_chip.yaml) | n/a |
| <img width="400" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/232d00a9-0f46-40e0-b1b0-2a8f7506ebe1"> |[MinRenovasjon_card](https://github.com/ArveVM/MyAssistedHome/blob/master/avm_yaml/dashboard/solutions/minrenovasjon_card.yaml) || n/a |


<br />
<br />

## improvements planned/project queue:
- Perhaps check out https://github.com/mampfes/hacs_waste_collection_schedule ?   It has functionality to Min Renovasjon - according to ThomasH  :)