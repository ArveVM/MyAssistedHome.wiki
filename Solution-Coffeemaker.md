### Why  
- Make a 'dumb' coffeemaker a bit smarter: start it with a button, and never worry about it being left on

<br/>

Focus so far have been on: 
- Button to turn on power-plug and start a timer
- Timer that turns the power-plug off again after a runtime set in the dashboard

<br/>

### Credits/inspiration:
- [thomasloven - coffeemaker.yaml](https://github.com/thomasloven/hass-config/blob/008f62dcb9d95c91556715be36be17b1138b2436/packages/coffeemaker.yaml)

<br/>

### Requirements/install tips/troubleshooting:
<details>
  <summary> Click to unfold list of booring requirements, tips etc </summary>

  ### [How to copy/install one of my solutions](https://github.com/ArveVM/MyAssistedHome/wiki/2.1-HA-base-configuration#how-to-copyinstall-one-of-my-solutions)
  <br/>

  ### Functionality used (other than what is builtin in my version of HA):
  - A power-plug (switch-entity) the coffeemaker is connected to
  - Optional: a physical button (event-entity, e.g. Zigbee-button via z2m)
  - [Packages-folder](https://github.com/ArveVM/MyAssistedHome/wiki/2.1-HA-base-configuration#packages-core-structure), to copy entire yaml-config in one file

  <br/>

  ### Install:
  - Copy `coffemaker.yaml` to your packages-folder
  - Change the two node-anchors at the top to your own entities:
    - `coffeemaker_switch` - the power-plug
    - `coffeemaker_button` - the physical button
  - Restart HA, and set the runtime on `input_number.coffeemaker_runtime` (starts at minimum, 5 min, first time)

  <br/>
 
  #### template-editor test-code:
  n/a

  ---

</details>

<br/>

## How it works (for me):
- Press button (dashboard `input_button.coffeemaker_start`, or physical button) -> power-plug ON + timer (re)started
- Power-plug turned ON any other way (app, plug-button) -> timer started
- Timer finished -> power-plug OFF
- Power-plug turned OFF manually -> timer cancelled
- `timer.coffeemaker` survives HA restarts

<br/>

| Card/chip preview |        Card      |    Config      |    Use case(s)    |
| ----------------- | ---------------- |--------------- |------------------ |
| n/a | n/a (todo) | coffemaker.yaml (draft, not published yet) | Start coffeemaker <br/> Adjust runtime |

<br/>

## Improvements planned/project queue:
- Card/chip for dashboard
- Move from draft to solutions

<br/>

## Solution history
- Nov 2026: Initial setup (draft)
