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
- Backup to folder /user/bck_staging/staging/ha_prod

**03:37 unraid CA Backup (appdata+flash)**
Stop dockers, create copy of flash-drive and create tar-files with selected dockers appdata-folders:
- Backup appdata to folder /user/bck_staging/staging/appdata
- Backup flash to folder /user/bck_staging/flash_raw

<details><summary>Click to see config/setup</summary>

  ### Functionality required:
  1. unRaid-plugin CA Backup/Restore Appdata
<img width="400" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/469035dd-64d4-4b20-be0b-543b977d24d9">
<img width="999" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/fc0e32fc-2757-4ab0-8e14-460f2523909b">


  2. Target-folder for backups ( /user/bck_staging/ )
<img width="999" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/b7594846-a2ae-41d8-bb05-7da0f12f328f">


  #### Setup CA-appdata:

  **Main:**

<img width="999" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/a209f7ce-4ae5-493f-8202-a6d0aaecad5f">
  
  **Pr container:**
  Skip=yes for HomeAssistant,, use HA's backup method
  StartOrder,,, must start Mosquitto before Z2m and Frigate

<img width="999" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/cbb2cc4f-5c0d-4468-9ee6-b9fdb9772fa4">


  Exclude updates on critical containers (ad-guard, Duplicacy, Frigate, HA, Mosquitto, Ngnix Proxy Manager, z2m )

<img width="999" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/a2628d3c-5aaf-4eef-9199-dac750b75631">


  **Custom bla bla**
 
<img width="547" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/25290d55-2555-495f-8bd2-2cb44033b870">

  ---

  <br />

</details>
<br />


# Backup-jobs:

**03:47 unraid User Script**, 
- tarball flash - tarball - localDR - copy to Array
- HA-backup - localDR - copy to Array - cleanup older than 10days in backup-folder
- appdata - localDR - copy to Array
<details><summary>Click to see config/setup</summary>

### Section1: Flash-drive
- make tar-ball of the 'CA Appdata backup' of the Flash-drive
- make local_dr copy of tarball
- make Array-copy of tarball

```ruby
#!/bin/bash


#### SECTION 1 ####------------------------------------------------------------------------------------------------------
# objective: AppdataBck is just copying the actual content of flash.drive,, 
# so make an effort of creating just one backup-file pr day
# pre-req:   
#   - CA-backup have copied 'flash-drive' to folder defined in source_appdatabck_flash_raw

echo ""
echo "### SECTION-1a: - Make tar-archive of CA-backup created unraid-flash-drive-copy. Name after time tar-file created"
source="/mnt/user/bck_staging/flash_raw/"
target_appdatabck_flash="/mnt/user/bck_staging/staging/flash/flash_bck-`(date +%y-%m-%d_%H-%M-%S)`.tar"
echo "# - Source - - - " $source 
echo "# - Target - - - " $target_appdatabck_flash
#tar -cf $target_appdatabck_flash $source

echo ""
echo "### SECTION-1b: - rsync flash-tar to LocalDR usb-ntfs-drive"
source="/mnt/user/bck_staging/staging/flash/"
destination="/mnt/disks/local_dr/flash_bck/"
echo "# - Source - - - - " $source 
echo "# - Destination: - " $destination
rsync -avzh $source $destination

echo ""
echo "### SECTION-1c: - rsync flash-tar to to Array"
destination="/mnt/user/CABackup2/rsyncBck/flash_bck"
echo "# - Source - - - - " $source 
echo "# - Destination: - " $destination
rsync -avzh $source $destination
```

### Section2: Appdata
- make local_dr copy of Appdata
- make Array-copy of Appdata

```ruby 
#### SECTION 2 ####------------------------------------------------------------------------------------------------------
# objective: AppdataBck is stopping dockers and creating clean tarballs of config/appdata, 
# which we want on Arra-bck and LocalDR
# pre-req:   
#   - CA-backup have copied 'appdata' in zipped-files pr docker into folder defined here as 'source'
echo ""
echo "### SECTION-2a: - rsync CAbackup-appdata-folder to LocalDR usb-ntfs-drive"
source="/mnt/user/bck_staging/staging/appdata/"
destination="/mnt/disks/local_dr/appdata_bck/"
echo "# - Source - - - - " $source 
echo "# - Destination: - " $destination
rsync -avzh $source $destination

echo ""
echo "### SECTION-2b: - rsync CAbackup-appdata-folder to Array"
destination="/mnt/user/CABackup2/rsyncBck/appdata_bck"
echo "# - Source - - - - " $source 
echo "# - Destination: - " $destination
rsync -avzh $source $destination
# lag slettejobb her også !!!
```


### Section3: HA-bck
- make local_dr copy of HA-backup
- make Array-copy of HA-backup


```ruby 
#### SECTION 3 ####------------------------------------------------------------------------------------------------------
# objective: Automation within HA is creating nigthly backup of HA-db and config, which we want on Arra-bck and LocalDR
# pre-req:   HA-automation have created backup-file into folder defined here as 'source'
echo ""
echo "### SECTION-3a: - rsync HA-backup-folder to LocalDR"
source="/mnt/user/bck_staging/staging/ha_prod/"
destination="/mnt/disks/local_dr/ha_bck/"
echo "# - Source - - - - " $source
echo "# - Destination: - " $destination
rsync -avzh $source $destination

echo ""
echo "### SECTION-3b: - Then cleanup HA-backup-folder,, delete files older than 10days"
# source: https://www.youtube.com/watch?v=MbNYSsVzWkM     https://drive.google.com/file/d/1igRb3tpUFVvvPngNnoiujJDhho5ThLoN/view    
#ENTER NUMERIC VALUE OF DAYS AFTER "-MTIME +"
echo "# - Source - - - - " $source
find "$source"* -mtime +10 -exec rm -rfv {} \;


echo ""
echo "### SECTION-3c: - rsync HA-backup-folder to Array"
destination="/mnt/user/CABackup2/rsyncBck/ha_bck"
echo "# - Source - - - - " $source 
echo "# - Destination: - " $destination
rsync -avzh $source $destination

echo "### SECTION-3d: - Then cleanup Array-backup-folder,, delete files older than 10days"
# then cleanup destination,, delete files older than 30days
echo "# - Destination: - " $destination
find "$destination"* -mtime +30 -exec rm -rfv {} \;

echo ""
echo ""
echo "# - done for today"
```
----
</details>


# Backup-jobs:

**03:27 - Cloud-backup HA**
Duplicacy "ha6_gDrive" to gDrive   (HA's backup-folder to G-drive)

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



