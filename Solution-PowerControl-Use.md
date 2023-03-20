Functionality required 
1. HACS PowerCalc integration - for easy grouping energy- and utility-meter-sensors 
4. Dashboard yaml-dashboard (but you can copy dashboard-code to UI-dashboard/card How it works 
Create total usage based upon reading from power-meter (EvaHan - Zigbee - Mqtt) 
grouping what is under control (power-metering), 
calculating some fixed, 
and using PowerCalc on the rest that is possible to estimate based upon states. 
Will try to calculate ungrouped

---

                                                  ArveVM, February.2023
# Power Control Use
### Why??  
- Get control over instant usage, grouped by major consumption-groups
- Logg historic usage.
<br />


## How it works (for me):
- Created sensors to get total consumption
- Adding groups for type of consumption, adding all power-metered sensors to applicable group
  - Creating "unlogged" as the difference between total and specified in groups
- Created cards for presentation, both instant usage and breakdown on groups.
<br />
<br />

## Use overview
|Card preview | Card |Config  |
| --------| ------------ |----- |
|<img width="224" alt="image" src="https://user-images.githubusercontent.com/96014323/221350637-1ab5aa45-7484-4a27-83f6-f2546ca94904.png"> | pwrctrl_use_price_card.yaml |- n/a |
|<img width="252" alt="image" src="https://user-images.githubusercontent.com/96014323/221350710-f586fd62-60f6-4f4f-810a-1855be0b2094.png"> | pwrctrl_use_card.yaml |- n/a |
|<img width="235" alt="image" src="https://user-images.githubusercontent.com/96014323/221351081-69be65de-e401-403a-8501-e4dff239cbe2.png">|pwrctrl_use_history_card.yaml| |



toDo:
- Rename tabbed card to use_main_card
- Rename use_card to use_grouped_card
- add screenshots and links to card-yaml



One tabbed card to gather sub-solutions in one view. Added one tab for documentation
<br />
<br />
<br />

|Inp  | Created | Name | Description |
| ----|--------|------|-------------|
| X | |sensor.evahan_power| instant total consumption i W from power-meter - provided by zigbee2mqtt from the [Evahan](https://www.zigbee2mqtt.io/devices/HSE2905E.html)|
|     | X       |sensor.pwrctrl_use_inst_energy|create Energy from Power (EvaHan only updates Energy hourly, so need an instant energy-sensor)|
|     | X       |sensor.pwrctrl_use_inst_energy_hourly | sum of used energy so far this hour|
|     | X       |sensor.pwrctrl_use_grouped | sum of many groups of power-sensors |
    
|     | X       |    |tons of sensors named something sensor.hastats_ebd_* |
|     | X       |sensor.hastats_ebd_total_checksum|   - counts sum of grouped-sensors in sensors against total number of sensors and if not 0 then you are missing sensor-count for one "entity-type"|



