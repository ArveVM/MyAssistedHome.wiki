
### Why  
- Need a way for the wife to control AdGuard (read; disable ad-blocking), so integrated it to HA and made a chip/popup from which we can control/disable adguard/filtering.

#### What is AdGuard?  
Adguard should be named "DNS and Adblocker", because that is the actual solution provided. However,, the wife have been presented Adguard at an earlier stage, and renaming to solution provided would cause confusion - so I'll stick to solution-name= tech which provides = Adguard
<br />

### Credits/inspiration:
- Thomash: lots of assistance and guiding: so hjuge thanks ;)
- [JuanMTech](https://www.juanmtech.com/block-ads-and-tracking-with-adguard-home-on-unraid-how-to)
- [NetworkChuck](https://www.youtube.com/watch?v=B2V_8M9cjYw)

### Requirements/install tips/troubleshooting:
<details>
  <summary> Click to unfold list of booring requirements, tips etc </summary>
  
  #### Functionality required (other than what is builtin in my version of HA):
  - https://www.home-assistant.io/integrations/adguard/
  - HACS: browser mod - for popup-functionality (now updated to browser_mod v2)
  - HACS: custom:button-card
  - HACS: custom:auto-entities
  Optional
  - Dashboard:
    * yaml-dashboard (but you can copy dashboard-code to UI-dashboard/card 

  <br />
 
  #### To install you should:
  - Installed AdGuard docker
  - Installed HA Adguard-integration
  - add config to AdGuard-docker  
  - created chip/popup to view status
  - first set up packages/solutions as specified elsewhere in my brilliant documentation. 
  - copy and insert code for card whereever suitable for your installation
  - redo/change to your naming standards  :)

  <br />
  
  #### template-editor test-code:
  nah,,

  <br />

  #### Other info:
  maybe someday I will document the docker-setup and adguard-config  ;),, just maybe,,,  
</details>

<br />
<br />

## How it works (for me):
- Add Adguard docker in unRaid. 
- Add Adguard integration in HA (point to docker ip/port)
- Add Adguard card (see below)
  - use card to toggle on/off as needed  
<br />
<br />

### AdGuard in HA:
|Card preview    |Card |Config|
| --------| ------------ |----- |
|  ![](https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/adguard_chip_disabled.png) ![](https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/adguard_chip_red.png) | [adguard_chip.yaml](https://github.com/ArveVM/MyAssistedHome/blob/cf0de17ac859307839b2e6dc53f9c2f600baf11a/dashboard/sol_cards/adguard_chip.yaml)  |   Adguard chip, red if filtering is off |
| ![](https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/adguard_card_compact.png) |[adguard_card.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/solutions/adguard_card.yaml)|- n/a <br /> - Adguard-integration configured in GUI <br /> - AdGuard Docker configured on unRaid|
| ![](https://github.com/ArveVM/MyAssistedHome/blob/master/dashboard/sol_cards/adguard_card_unfolded.png) | adguard_card.yaml |unfolded |


<br />
<br />


## improvements planned/project queue:
- Better documentation of server/docker setup
- might do something with history/graphs  etc?
- slight adjustment towards new layout (this is not good at all :( )
