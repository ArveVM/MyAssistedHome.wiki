> **What:** One place to send messages - spoken on speakers, or pushed to phones.  
> **Status:** testing · **Area:** whole house · **Label:** announce  
> **Files:** [notify.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/packages/solutions/general/notify.yaml)  
> **Needs:** TTS-entity (Google Translate) · Cast speakers with area/floor · HA Companion app on phones

<br/>

## Why
- Today every solution has its own `tts.google_say` and notify-group, so the same code is repeated in washer, dryer, dishwasher, kids bedtime...
- Want automations to only say *what* and *to whom* - the solution decides *how*

**Scope / not included:** repeating alerts (`alert:`) stay in each solution (e.g. fridge). House-modes (Home/Away/Night) are a separate solution.

<br/>

## How it works
```mermaid
flowchart LR
  A[Any automation] --> S[script.announce]
  A --> P[script.notify_phones]
  S -- speakers --> SP[One / several speakers]
  S -- floor --> FL[All 'announce'-speakers on floor]
  P -- group --> PA[Parents]
  P -- group --> KI[Kids]
  P -- group --> FA[Family]
```
- **Speakers:** `script.announce` - pick speakers, or a floor (speakers with label `announce`). Sets volume, speaks, restores volume. Queued so messages don't overlap
- **Phones:** `script.notify_phones` - pick group parents / kids / family. Keeps phone-features (actions, priority, channels)

<br/>

## Setup
Follow [How to copy/install one of my solutions](https://github.com/ArveVM/MyAssistedHome/wiki/2.1-HA-base-configuration#how-to-copyinstall-one-of-my-solutions), with these inputs:
- **Anchors:** `tts_engine` (tts-entity) · `announce_label` · phone-groups `parents` / `kids` (todo)
- **UI:** add label `announce` to speakers that may talk · give each speaker an area, each area a floor

<br/>

## Dashboard
| Preview | Card | Use case |
| ------- | ---- | -------- |
| todo | todo | Test-announce, quiet-hours on/off |

<br/>

## Troubleshooting
- todo

<br/>

## Credits
- todo

<br/>

## Roadmap / History
**Planned:**
- `script.announce` (speakers)
- `script.notify_phones` (phones, groups parents/kids/family)
- Quiet hours - no speakers at night, push to phones instead
- Move existing users over, one by one: washer, dryer, dishwasher, kidL/kidM bedtime, fridge-alert
- Replace notify-group and media_player-groups in `mi_casa.yaml`

**ToDo - notes/ideas (from old "Alert and Notify"-page):**
- Concept for alerts: [Simple and effective alerting](https://community.home-assistant.io/t/simple-and-effective-alerting/394027)
- Starting point was `kitchen_fridge.yaml`
- Follow up on cert-expiry: [Apocrathia - notification.yaml](https://github.com/Apocrathia/home-assistant-config/blob/master/packages/system/notification.yaml)
- Move toDo-solution to "dismissable alerts"? [ha-alert component](https://design.home-assistant.io/#components/ha-alert)
- Docs: [alert](https://www.home-assistant.io/integrations/alert/) · [notify](https://www.home-assistant.io/integrations/notify/) · [notify-groups](https://www.home-assistant.io/integrations/group/#notify-groups)

**History:**
- Nov 2026: Renamed from "Alert and Notify", restructured as planned solution
