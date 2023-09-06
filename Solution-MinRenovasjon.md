### Why  
- Had a couple of attempts on garbage collection,, which did not fulfill requirements:
  - Need to have chip to warn if garbage today, tomorrow or how many days (easy-peasy)
  - Need structured overview of next dates for collection - - no good solution until now ;)

Focus so far have been on: 
- Easy overview, short term in chip, medium/long.-term in popup.-calendar
- testing out different "Min Renovasjon integrations" - see history-section

<br />

### Credits/inspiration:
- Ronny Rusten, copy concept of chip/count days
- https://github.com/giaever-online-iot   - creator of MinRenovasjon - Home Assistant integration (HACS)
- [Petro](https://community.home-assistant.io/u/petro) from HA-community for "days until event in calendar-template"

<br />

### Requirements/install tips:
<details>
  <summary> Click to unfold list of booring requirements, tips etc </summary>
  
  ### [How to copy/install one of my solutions](https://github.com/ArveVM/MyAssistedHome/wiki/2.1-HA-base-configuration#how-to-copyinstall-one-of-my-solutions)
  <br/>

  ### Functionality required (other than what is builtin in my version of HA):
  - HACS: https://github.com/giaever-online-iot/hacs-home-assistant-minrenovasjon
  - HACS: Lovelace-Mushroom card-package
  - HACS: browser mod - for popup-functionality
  - HACS: Atomic-calendar-revive
  - [Packages-folder](https://github.com/ArveVM/MyAssistedHome/wiki/2.1-HA-base-configuration#packages-core-structure), to copy entire yaml-config in one file
  - [YAML-dashboard](https://github.com/ArveVM/MyAssistedHome/wiki/2.2-HA-Presentation#both-gui-and-yaml-dashboard) - easy share config, can use !include and re-use cards
    - as an option you can copy dashboard-config to UI-dashboard/card - but not if !include is used,,
  
  <br/>
 
  #### To install you should:
  - Install HACS-integration, setup according to developers guide
  - I've 'anonymized' the calendar name and sensors, so I can share screen at workshops and code here at GitHub
  - copy and insert code for card whereever suitable for your installation
  - redo/change to your naming standards  :)
  
  <br/>
  
  #### template-editor test-code:
  n/a
  
  ---
    
</details>

<br />

## How it works (for me):
- Integration is set up to get data from MinRenovasjon-app to a calendar
  - All sensors renamed (removed adress from sensor-name)
  - In the integration it is defined which types of garbage is added to my garbage-calendar, you need to pick them in the GUI-config
- Then I've got a chip showing Orange the day before collection, and red the day of collection, else it is grey (OK)
  - click the chip, and you get a popup with the calendar-entries for the next 100 days

<br />

| Card/chip preview |        Card      |    Config      |    Use case(s)    |
| ----------------- | ---------------- |--------------- |------------------ |
| <img width="100" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/19a79c7d-7ab2-40a1-8a0e-a0b89bf331e5">|[MinRenovasjon_chip.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/minrenovasjon_chip.yaml) | n/a | Mushroom chip: <br/> - add to dashboard(s) as entry point for solution, <br/> - click to expand card <br/> - icon-colour: red if bin-day, orange icon if tomorrow, else 'disabled' |
| <img width="1000" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/232d00a9-0f46-40e0-b1b0-2a8f7506ebe1"> |[MinRenovasjon_card.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/minrenovasjon_card.yaml) || Overview of different types of trash-collection for  100 days <br/> (some limitation in integration on #of collections pr type!) |

<br/>

## Improvements planned/project queue:
- Perhaps check out https://github.com/mampfes/hacs_waste_collection_schedule ?   It has functionality to Min Renovasjon - according to ThomasH  :)
- might gather card and chip together in a cardchip-file,, not really going to add that card anyware without starting from the chip- will I??

<br/>

## Solution history
- Aug 2023: Improved card, better overview of timer, improved solution documentation
- May 2023: Initial setup  

- This One;  https://github.com/giaever-online-iot/hacs-home-assistant-minrenovasjon       - a different take, puts all future vaste-dates into a local HA-calendar,, so it can be both viewed as a calendar, and calculate days until next etc.
- second one: https://github.com/eyesoft/home_assistant_min_renovasjon     - great improvement, better setup/guidance to adresses etc, but uses single sensors pr garbage-type
- first one: https://github.com/Danielhiversen/home_assistant_min_renovasjon     - great at first, but did not update when changed fractions,, and used single sensors
