> **What:** Start a 'dumb' coffeemaker with a button - speakers announce the ready and off durations, say when coffee is ready, and a timer turns it off again.  
> **Status:** draft · **Area:** kitchen · **Label:** coffeemaker (planned)  
> **Files:** `packages/solutions/areas/kitchen/coffemaker.yaml` · card: todo  
> **Needs:** power-plug (switch) · optional physical button (event) · [[Solution-Notify]] for speaker-messages

<br/>

## Why
- Coffeemaker has no auto-off, and is easily left on for hours
- Want one press to start it, be told when coffee is ready, and never think about turning it off

**Scope / not included:** no scheduled morning start (yet), no power-measuring of brew-done

<br/>

## How it works
```mermaid
flowchart LR
  B[Buttons<br/>Namron, ...] --> S[script.coffeemaker_start]
  V[Dashboard / voice /<br/>NFC / automations] --> S
  P[Plug ON from<br/>app / plug-button] --> S
  S --> ON[Plug ON]
  S --> A[Speakers:<br/>ready and off durations]
  S --> TR[Timer ready]
  S --> TO[Timer off]
  TR -- finished --> R[Speakers:<br/>'Kaffien er klar']
  TO -- finished --> OFF[Plug OFF +<br/>'Kaffitraktaren er skrudd av']
  X[Plug OFF<br/>any way] --> C[Both timers cancelled]
```
- **One verb:** `script.coffeemaker_start` = plug ON + (re)start both timers + announce both durations in minutes. Already on = new brew
- **Any input** can call it: add buttons to the anchor-list, or call the script from dashboard, voice, NFC-tag, other automations
- **My setup:** Namron K8 in kitchen, row 4 right button (`off_l4`) - called from the switch's own automation in `kitchen_switch3.yaml`
- Plug turned ON elsewhere also starts timers. Plug OFF (any way) cancels them
- Both timers count from start: e.g. ready after 6 min, off after 30 min
- Timers survive HA restarts (`restore: true`)

<br/>

## Setup
Follow [How to copy/install one of my solutions](https://github.com/ArveVM/MyAssistedHome/wiki/2.1-HA-base-configuration#how-to-copyinstall-one-of-my-solutions), with these inputs:
- **Anchors:** `coffeemaker_switch` (power-plug) · `coffeemaker_speakers` (who hears the messages) · `coffeemaker_buttons` (list of buttons) · `coffeemaker_button_presses` (which presses count, `[]` = any)
- **Settings:** `input_number.coffeemaker_ready_min` (coffee ready) · `input_number.coffeemaker_off_min` (plug off)

<br/>

## Dashboard
| Preview | Card | Use case |
| ------- | ---- | -------- |
| todo | todo | Plug on/off, time until ready/off, both sliders |

<br/>

## Troubleshooting
- **Button does nothing:** check the entity-id in `coffeemaker_buttons`, and that the press is in `coffeemaker_button_presses` (see the button's `event_type`-attribute, or the state of a z2m `sensor.*_action`)
- **No "ready"-message:** ready-time must be shorter than off-time - the message is skipped if the plug is already off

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
- Nov 19 2026: Start announcement gives the coffee-ready and coffeemaker-off durations in minutes
- Nov 2026: `script.coffeemaker_start` as the one entry-point, list of buttons with press-filter (Namron)
- Nov 2026: Dashboard-button removed - everything follows the plug, physical button toggles it
- Nov 2026: "Coffee ready"-message with own timer, automations merged into one
- Nov 2026: Speaker-message when turned off (via Solution-Notify)
- Nov 2026: Initial setup (draft)
