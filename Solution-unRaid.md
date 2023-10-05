### Why ??  
- I'm actually rather fond of facts,, so looking at server/docker performance ,, is a must ;)

<br/>

### Credits/inspiration:
- Thomas,, pointed me to https://github.com/EvisHome where I started picking up the smallest of things,,,

<br/>

### Requirements/install tips:
<details>
  <summary> Click to unfold list of booring requirements, tips etc </summary>
  
  ### [How to copy/install one of my solutions](https://github.com/ArveVM/MyAssistedHome/wiki/2.1-HA-base-configuration#how-to-copyinstall-one-of-my-solutions)
  <br/>

  #### Functionality required (other than what is builtin in my version of HA):
  - HACS: Lovelace-Mushroom card-package
  - HACS: browser mod - for popup-functionality
  - Unraid API
  - Glances
  - Monitor Docker
  - HACS: custom:auto-entities
  - [Packages-folder](https://github.com/ArveVM/MyAssistedHome/wiki/2.1-HA-base-configuration#packages-core-structure), to copy entire yaml-config in one file
  - [YAML-dashboard](https://github.com/ArveVM/MyAssistedHome/wiki/2.2-HA-Presentation#both-gui-and-yaml-dashboard) - easy share config, can use !include and re-use cards
    - as an option you can copy dashboard-config to UI-dashboard/card - but not if !include is used,,
    
  <br/>
  
  #### template-editor test-code:
  n/a

</details>

<br/>

### Table of contents:

### Table of contents:
- [unRaid dockers running](#unraid-dockers-running) - View al dockers not running,, can turn them on
- [unRaid dockers not running](#unraid-dockers-notrunning) - View al dockers not running,, can turn them on
- [unRaid dockers running](#unraid-dockers-running) - View al dockers not running,, can turn them on

<br />
<br />

## How it works (for me):
- Created sensors to count different KPI's of my HA-installations "growth". Added sensors as long term statistics - so we can see (and graph) long term trends
- Adding sub-solutions for each type of stats, so that it is easier to grasp concept of each "kpi-group"
  - Adding card for each sub-solution
- Adding tabbed card to combine all sub-solutions in one card - with link to documentation.
  - and a chip to easily place link on dashboard.
<br />
<br />

## HAstats-main
| Card/chip preview |        Card      |    Config      |    Use case(s)    |
| ----------------- | ---------------- |--------------- |------------------ |
|   insert card-picture| insert card-link | link to yaml-config| list use-cases <br/>- Link to Solution documentation|
|  <img width="800" alt="image" src="https://user-images.githubusercontent.com/96014323/213890190-2dc63605-e8f2-4f1f-b031-0ab61f47931e.png"> |[HAstats-card](https://github.com/ArveVM/MyAssistedHome/tree/master/dashboard/sol_cards/hastats_card.yaml)| n/a | - Overview of all cards in a tabbed-card <br/>- Link to Solution documentation |

<br/>

## HAstats-Integrations
- Sub-solution, own card and config-yaml
- Start-time integration gives sensor with attributes of all loaded integration and their "startup-time".  
- Using history-explorer-graph with long-term statistics enabled, so the configured sensor with long term statistics enabled are visible.  

| Card/chip preview |        Card      |    Config      |    Use case(s)    |
| ----------------- | ---------------- |--------------- |------------------ |
|   <img width="1200" alt="image" src="https://user-images.githubusercontent.com/96014323/213888773-1a695b5d-7955-4c1c-b4b0-12a4e21f83d2.png"> |  [HAstats_integrations_card](https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/hastats_integrations_card.yaml) | [HAstats_integrations.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/packages/solutions/hastats_integrations.yaml) | - view development in number of integrations <br/> - click to list all integrations |
|   <img width="1200" alt="image" src="https://user-images.githubusercontent.com/96014323/213888991-09ed22f6-dd4e-4095-8800-51b47aae3da1.png">|Popup "Integrations by startup-time" | - list all integrations <br/> - see startup-times (dependencies will heavily skew this!!) |

<br/>

## HAstats-Entities By Domain (ebd)
- Sub-solution, own card and config-yaml
- Manually created sensors to count entities pr respective domains.  
- Using history-explorer-graph with long-term statistics enabled, so the configured sensor with long term statistics enabled are visible.  

| Card/chip preview |        Card      |    Config      |    Use case(s)    |
| ----------------- | ---------------- |--------------- |------------------ |
|   <img width="800" alt="image" src="https://user-images.githubusercontent.com/96014323/213890691-5e39a084-b6c3-403b-a264-cbd3fb7a9aeb.png"> |[HAstats_ebd_card](https://github.com/ArveVM/MyAssistedHome/tree/master/avm_yaml/dashboard/solutions/hastats_entities_by_domain_card.yaml) |[hastats_ebd.yaml](https://github.com/ArveVM/MyAssistedHome/tree/master/packages/solutions/hastats_ebd.yaml)|  - Overview of count in entities <br/>- click for details |
|   <img width="800" alt="image" src="https://user-images.githubusercontent.com/96014323/213891309-5a815a73-2ceb-4997-a2c6-904856c35446.png">|Popup "Total"||
|   <img width="800" alt="image" src="https://user-images.githubusercontent.com/96014323/213891466-fa4ceb80-8916-4471-9b60-ac3b88dd609f.png">|Popup "Sensors"||
|   <img width="800" alt="image" src="https://user-images.githubusercontent.com/96014323/213891537-2f5b7a3b-3efd-4c7f-89aa-e55dd60b0765.png">|Popup "Automations"||
||etc on scripts and lights||


NB; sensor.hastats_ebd_total_checksum   - counts sum of grouped-sensors in sensors against total number of sensors and if not 0 then you are missing sensor-count for one "entity-type" - look in troubleshooting for code 

<br/>

## HAstats-YAML line count
- Sub-solution, own card and config-yaml
- Organized yaml-config in separate folder, and the same with Dashboard
- Manually created sensors to count yaml-lines pr respective folders.  
- Using history-explorer-graph with long-term statistics enabled, so the configured sensor with long term statistics enabled are visible. 
- Please note that YAML-count includes empty lines and comments,,, but I'll further invest in using wiki and not config/dashboard-yaml for comments,, so it will get realistic sometime in the future.

| Card/chip preview |        Card      |    Config      |    Use case(s)    |
| ----------------- | ---------------- |--------------- |------------------ |
|   <img width="800" alt="image" src="https://user-images.githubusercontent.com/96014323/213894001-746ff150-d97b-44ce-b7d4-06a3b5f9f83e.png"> |[HAstats_yaml_lines_card](https://github.com/ArveVM/MyAssistedHome/tree/master/dashboard/sol_cards/hastats_yaml_lines_card.yaml) | [hastats_yaml_lines.yaml](https://github.com/ArveVM/MyAssistedHome/tree/master/packages/solutions/hastats_yaml_lines.yaml) | - see development in config/dashboard #lines |

<br/>

## HAstats-DB
- Sub-solution, own card and config-yaml
- Created sensor to monitor db-size
- Using history-explorer-graph with long-term statistics enabled, so the configured sensor with long term statistics enabled are visible. 

| Card/chip preview |        Card      |    Config      |    Use case(s)    |
| ----------------- | ---------------- |--------------- |------------------ |
|   <img width="800" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/10485384-c5cb-42e2-bcf5-37b41071e44f">|[HAstats_db_card](https://github.com/ArveVM/MyAssistedHome/tree/master/dashboard/sol_cards/hastats_db_card.yaml) | [hastats_db.yaml](https://github.com/ArveVM/MyAssistedHome/tree/master/packages/solutions/hastats_db.yaml)| view development in: <br/>- DB-size <br/>- states <br/>- longterm-statistics <br/>- short-term-statistics|

<br/>





## Improvements planned/project queue:
- might want to move the system_monitor.yaml sensors here (as there is no config of the integration)
- general performance on server,,,

<br/>

## Solution history
- Oct 2023: improved dockumentation, setup autoenties pr docker 
- Aug 2023: Initial setup  