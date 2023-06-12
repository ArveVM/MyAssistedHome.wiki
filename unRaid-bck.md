# Restore-Bck 

Creating different backup-jobs/types to be able to restore as required. 
Different types of backup are created for different restore requirements:

## Local Disaster Recovery (local_dr):
In case of hardware failure, a local copy of data/config/setup is required for setup of new server.
Just now, the plan is an usb-drive attached to server with rsync job with the most nessesary 
guess 7days of nightly backup is.


## offSite Disaster Recovery:
In case of site-failure (fire etc) it also need offsite sync.
As of now - managed with cloud point in time,,, not an ideal solution, but "good enough for now"


## Local Point-in-time Recovery:
In case of data delete/corruption, wrong files have been changed, it is useful to go back in time (most likely something I've cocked up myself), I need point-in-time recovery.
Using mostly default Duplicacy-settings to concolidate data (with deduplication)
-  1:1800 - Keep no revisions older than 1800 days
-  7:60  - Keep a revision every 7 days for revisions older than 30 days
-  1:14  - Keep a revision per (1) day for revisions older than 10 days



# Backup-jobs/tasks to enable restore:

## Staging - "preparation"
Own SSD-drive with user-share /user/bck_staging/ where I first gather some data:

**03:07 HA-backup-job**, create database-consistant tar-file with config and db each night: [backup.yaml](https://github.com/ArveVM/MyAssistedHome/blob/master/avm_yaml/packages/solutions/backup.yaml)
Backup to folder /user/bck_staging/staging/ha_prod

**03:37 unraid CA Appdata Backup**
Stop dockers, create copy of flash-drive and create tar-files with selected dockers appdata-folders:
Backup appdata to folder /user/bck_staging/staging/appdata
Backup flash to folder /user/bck_staging/flash_raw
Tarball flash_raw-content to folder /user/bck_staging/staging/flash

<details><summary>Click to see config/setup</summary>

  ### Functionality required:
  1. unRaid-plugin CA Appdata backup/restore
  4. Target-folder for backups

  #### Setup CA-appdata:
  
  <img width="999" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/340f7faf-2217-47e6-a1d8-4b4836abe513">


 
  Excluded content:
  ```ruby
  /mnt/user/appdata/ha1/,/mnt/user/appdata/ha6
  ```

  #### Setup CA-appdata-Advanced

  Exclude the HA-dockers from restart - as they have seprate backup procedure

  <img width="999" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/d2020dc4-6b2a-48ee-b710-a65b5d84dcec">

  ---

  <br />

</details>
<br />

**03:47 unraid User Script**, create local_dr and some cleanup
<details><summary>Click to see config/setup</summary>

- make tar-ball of the CA appdata backup of the Flash-drive
  ```ruby
  #### SECTION 1 ####------------------------------------------------------------------------------------------------------
  # Make tar-archive of zip-folder that CAbackup created from the unraid-flash-drive. Name after time tar-file created
  tar -cf /mnt/user/CABackup2/rsyncBck/flash_bck/flash_bck-`(date +%y-%m-%d_%H-%M-%S)`.tar /mnt/user/CAbackup/flash_bck/
  tar -cf /mnt/disks/local_dr/flash_bck/flash_bck-`(date +%y-%m-%d_%H-%M-%S)`.tar /mnt/user/CAbackup/flash_bck/
  ```

- make local_dr copy of appdata backup 
  ```ruby
  #### SECTION 2 ####------------------------------------------------------------------------------------------------------
  # sync zip-folders that CAbackup created from the unraid-flash-drive. 
  # CAbackup is cleaning up - so old backups will be removed from source,,, so the destination should also be "synced clean" 
  source="/mnt/user/CAbackup/appdata_bck/"
  destination="/mnt/user/CABackup2/rsyncBck/appdata_bck/"
  destination2="/mnt/disks/local_dr/appdata_bck/"
  rsync -avzh $source $destination
  rsync -avzh $source $destination2
  ```

- make local_dr copy of HA backup 
  ```ruby
  #### SECTION 3 ####------------------------------------------------------------------------------------------------------
  # first sync backups that HA creates from scheduled tasks within HA
  sourceHA="/mnt/user/appdata/ha6/backups/"
  destinationHA="/mnt/user/CABackup2/rsyncBck/ha_bck/"
  destinationHA2="/mnt/disks/local_dr/ha_bck/"
  rsync -avzh $sourceHA $destinationHA
  rsync -avzh $sourceHA $destinationHA2

  # then cleanup source,, delete files older than 10days
  # source: https://www.youtube.com/watch?v=MbNYSsVzWkM     https://drive.google.com/file/d/1igRb3tpUFVvvPngNnoiujJDhho5ThLoN/view    
  #ENTER NUMERIC VALUE OF DAYS AFTER "-MTIME +"
  find "$sourceHA"* -mtime +10 -exec rm -rfv {} \;

  # then cleanup destination,, delete files older than 10days
  find "$destinationHA"* -mtime +10 -exec rm -rfv {} \;
  ```

----
</details>


# Backup-jobs:

**03:27 - Cloud-backup HA**
Duplicacy "ha6_gDrive" to gDrive   (HA's backup-folder to G-drive)

**03:37 unraid CAbackup**
  - Appdata, tar to /mnt/user/CAbackup/appdata_bck/
  - Flash-drive (unraid base-setup and license) copy to /mnt/user/CAbackup/flash_bck/

**04:07 CAbackup to G-drive**
  - Duplicacy "AppdataG-drive" to gDrive 
  - CAappdata copy every night to unraid-array /CAbackup/flash_bck

**04:27 Point in time on Array**
  - Duplicacy "LocalArrayOLD"

**04:37 Point in time on Array**
  - Duplicacy "LocalArray"
    appdata
    ha6/backups



Devices:  [WD WD10000EB035-01 Elements](https://www.amazon.co.uk/WD10000EB035-01-Elements-power-supply-adapter/dp/B004P1YF0G)



Erlend's tips om sjekk av backup:
  - platform: command_line    
    command: find /home/erlends/privat -type f -mmin -720

Kenneth's tips om unmounting devices:

i unRaid console, bruk 'df -h' for å liste disker,,, sjå den du har problemer med unmounting på, og kjør så kommandoen 'umount /dev/sdb1 -f' (der dsb1 er indikator på local_dr som var issue med her,,,)

<img width="428" alt="image" src="https://user-images.githubusercontent.com/96014323/233487321-f93ac59d-4050-4236-ada7-4435db836fd4.png">



