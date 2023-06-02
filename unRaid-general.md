## Why?
Placeholder for unRaid tips and tricks


**Startup-tips**
- guide/knowhow unraid; https://www.youtube.com/watch?v=TYxhP7lYjZQ
- [Ibracorp Unraid: Docker Tips & Tricks You Should Know in 6.9](https://www.youtube.com/watch?v=5djWF57B9LE)

### General Linux commands:
<details>
  <summary> Click to unfold tips etc </summary>
  
  #### No Linux-guy,, so need some guidance/cheatcodes:
  - https://kinsta.com/blog/linux-commands/#linux-commands-cheat-sheet

  - df -h
    ```
    root@unraid1:~# df -h
    Filesystem      Size  Used Avail Use% Mounted on
    /dev/loop2       40G   12G   28G  31% /var/lib/docker
    /dev/sdg1       932G   26G  906G   3% /mnt/disks/local_dr
    root@unraid1:~# umount /dev/sdg1
    ```

    - rsync -avh "source" "destination"                  
    - rsync -avh "/mnt/disks/ArveBackup/" "/mnt/user/ArvePriv/ArveArchive/MiniUSB"

</details>

<br />
<br />


**Plugin-list**

<img width="400" alt="image" src="https://github.com/ArveVM/MyAssistedHome/assets/96014323/e275820a-bb5d-4152-b912-1def484aa4c8">