Source=HAOS,, target=unraid-container

### 1. Backup Source (google-drive backup)

### 2. deploy target-container with same core-version as Source  - lock version to source-version


.. add screenshot of config



### 3. unpack backup-tar (the core-part of it) where unraid dynamix-file-manager can access it

### 4. restore selected parts of backup (don't want the add-on-parts and some things decommisioned:

- stop docker
- select source-folders/files:

<img width="406" alt="image" src="https://user-images.githubusercontent.com/96014323/224941397-18414fd1-80db-4021-a852-12870b7c87fc.png">

select target:

<img width="445" alt="image" src="https://user-images.githubusercontent.com/96014323/224941568-79830b2f-87ac-40d1-9c8a-03e91dbe8d18.png">



Cleanup permissions (because I'm a noob and unzipped tar-backup with a windows-laptop:):

<img width="783" alt="image" src="https://user-images.githubusercontent.com/96014323/224941922-51b1c6e0-c703-40e2-b723-d6870fa7651c.png">


### 5. Update new ip/port/external-access
in secrets.yaml, update secrets_
- HA_ip: 192.168.2.???
- HA_internal_url: "http://192.168.2.???:????"
- HA_external_url: "https://???.???.duckdns.org"

in http.yaml, update port:
- server_port: ????


### 6. start docker
connect to whatever was specified as 'HA_internal_url' in secrets

### 7. cleanup cloud/web-requirements:

<img width="239" alt="image" src="https://user-images.githubusercontent.com/96014323/224944539-9f25a543-4b9d-4e8c-ba46-6fd0b10c416f.png">

in HACS:
- upgrade xplora, 

<img width="514" alt="image" src="https://user-images.githubusercontent.com/96014323/224946806-d3f9c4ff-affd-4d92-be5d-04f30a868ec0.png">


in HACS:
- re-download Monitor Docker
- rename monitor_docker.yaml to xxx.yaml----1 from packages (so it is loaded and not failing 
- re-download Nordpool
- rename nordpool.yaml from packages (so it is not (so it is loaded and not failing 

restart










