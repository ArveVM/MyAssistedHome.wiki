Restore-Bck# 

Creating backups to be able to restore. Different types of backup for different requirements for restore

# Disaster Recovery:
In case of hardware failure, a local copy of data/config/setup is required
just now, the plan is an usb-drive attached to server with rsync job with the most nessesary 
guess 7days of nightly backup is.
In case of site-failure (fire etc) it also need offsite sync.



# Point-in-time recovery:
In case something has been changed, it is useful to go back in time (most likely something I've cocked up myself)
Using part of the disaster-datasets for this, and then some 
Aiming for 
- daily backups for 7days
- monthly backups stored 12 months
- yearly backup stored forever



# Backup-jobs
1. 03:07 - HA db+config
   - job in backup.yaml to schedule HA-internal backup (to folder on HA-docker

2. 03:27 - Cloud-backup HA
  - Duplicacy "ha6_gDrive" to gDrive   (HA's backup-folder to G-drive

3. 03:37 unraid CAbackup
  - Appdata, zip to /mnt/user/CAbackup/appdata_bck/
  - Flash-drive (unraid base-setup and license) copy to /mnt/user/CAbackup/flash_bck/

4. 03:47 unraid user-script
   - tar /CAbackup/flash_bck/ til CABackup2/rsyncBck/flash_bck
   - rsync /CAbackup/appdata til /mnt/user/CABackup2/rsyncBck/appdata_bck/
   - rsync /appdata/ha6/backups/ til /CABackup2/rsyncBck/ha_bck/
   - slett HA-source-backups eldre enn 10dg
   - slett HA-destination-backups eldre enn 10dg

5. 04:07 CAbackup to G-drive
  - Duplicacy "AppdataG-drive" to gDrive 
   - CAappdata copy every night to unraid-array /CAbackup/flash_bck

6. 04:27 Point in time on Array
  - Duplicacy "LocalArrayOLD"

6. 04:37 Point in time on Array
  - Duplicacy "LocalArray"
    appdata
    ha6/backups




Backup of docker-appdata-folders
stop selected dockers at 03:07 and copy appdata-folders to Array
then start dockers


Erlend's tips om sjekk av backup:
  - platform: command_line    
    command: find /home/erlends/privat -type f -mmin -720



<img width="657" alt="image" src="https://user-images.githubusercontent.com/96014323/227234965-1e64daa2-27ba-453b-8a68-566f3bc2c13f.png">

/mnt/user/appdata/HA-test/,/mnt/user/appdata/ha-test2/,/mnt/user/appdata/ha-test3/,/mnt/user/appdata/ha6/,/mnt/user/appdata/HAp6/,/mnt/user/appdata/homeassistant/


<img width="643" alt="image" src="https://user-images.githubusercontent.com/96014323/227242222-a265b858-7d2a-4d8f-8ddf-5f96fe4e795b.png">
