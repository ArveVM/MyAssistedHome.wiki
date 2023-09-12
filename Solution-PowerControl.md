                                                  ArveVM, February.2023
# Power Control

#### Power Control?  
Power control is  a collection of functionality to gain control over power consumed, and control usage.
it is devided into sub-packages, which in themselves perform some kind of control

## Why Powercontrol?  
- Knowledge; how much power do we use, in different categories at different times - mainly solved by "Use"
- Control hourly usage; in Norway we have hourly tariffs on max usage pr hour, so it is a point to control usage within a set treshold
  - treshold must be editable, so one have one treshold one month and might increase/decrease next month
- Control main fuse; ensure max capacity of load is not exceeding main-fuse capacity (just a formailty, requirement for government refund (Enova) for smart-home solutions in Norway
- Cost - pending  - must get control over cost pr hour for each of groups that use electricity
<br />



### Table of contents:
|Chapter   | Description/purpose                |
| --------| ----------------------------------- |
|Parent solution| High level view - how it works|
|[[Solution-PowerControl-Use-Grouped]] | current consumption grouped, create group power-sensors and utility meters |
|[PwrCtrl Limit](#XXXXXXXXXXXXXXX)|Limit hourly usage|
|[PwrCtrl Mainfuse](#XXXXXXXXXXXXXXX)|Limit mainfuse capacity usage|

<br />
<br />



