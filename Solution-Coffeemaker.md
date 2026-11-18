> **What:** Start a 'dumb' coffeemaker with a button - a timer turns it off again.  
> **Status:** draft · **Area:** kitchen · **Label:** coffeemaker (planned)  
> **Files:** `packages/solutions_draft/coffemaker.yaml` · card: todo  
> **Needs:** power-plug (switch) · optional physical button (event)

<br/>

## Why
- Coffeemaker has no auto-off, and is easily left on for hours
- Want one press to start it, and never think about turning it off

**Scope / not included:** no scheduled morning start (yet), no power-measuring of brew-done

<br/>

## How it works
```mermaid
flowchart LR
  B[Dashboard button<br/>or physical button] --> ON[Plug ON]
  B --> T[Timer start<br/>runtime min]
  M[Plug ON from app<br/>or plug-button] --> T
  T -- finished --> OFF[Plug OFF]
  X[Plug OFF manually] --> C[Timer cancel]
```
- Pressing the button while running restarts the timer (= more time)
- Timer survives HA restarts (`restore: true`)

<br/>

## Setup
Follow [How to copy/install one of my solutions](https://github.com/ArveVM/MyAssistedHome/wiki/2.1-HA-base-configuration#how-to-copyinstall-one-of-my-solutions), with these inputs:
- **Anchors:** `coffeemaker_switch` (power-plug) · `coffeemaker_button` (physical button, optional)
- **Settings:** `input_number.coffeemaker_runtime` - minutes before plug turns off

<br/>

## Dashboard
| Preview | Card | Use case |
| ------- | ---- | -------- |
| todo | todo | Start button, timer remaining, runtime slider |

<br/>

## Troubleshooting
- **Physical button does nothing:** check it is an `event.*` entity. If it's a z2m `sensor.*_action`, the trigger needs a filter on the action (e.g. `single`)

<br/>

## Credits
- [thomasloven - coffeemaker.yaml](https://github.com/thomasloven/hass-config/blob/008f62dcb9d95c91556715be36be17b1138b2436/packages/coffeemaker.yaml)

<br/>

## Roadmap / History
**Planned:**
- Card/chip for dashboard
- Labels via Spook
- Move from draft to solutions

**History:**
- Nov 2026: Initial setup (draft)
