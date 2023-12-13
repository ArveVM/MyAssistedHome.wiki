## Why?
Get simple HA install, available on same level of config as other dockers

## How?
add as docker,, see general unRaid 

**PS: renamed docker, using non-standard port and have mapped separate hard-disk for backups**
Have used to have several versions/HA-dockers runing paralell,,, so ended up with strange naming and port for the prod-HA :)
if statring from scratch i would keep standard name and port
For backup it is better to keep it off the appdata-drive in case of drive failure,,,  see unraid bck for further info on backup-procedure

**Setup Docker:**
<img width="900" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/20730d3b-8072-435c-a4b1-112053219fde">


**Setup docker-start-sequence:**
Since Mosquitto need to run before z2m/ha,, (and Frigate) this is how you arrange the dockers for right start-sequence and add a bit of a wait to ensure that Mosquitto is properly started:
<img width="547" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/b2ba5904-8835-466b-8896-a799c5af9a51">
