

https://stackoverflow.com/questions/5900050/sqlite-table-disk-usage

select name, sum(pgsize)/1000000 as size from dbstat group by name order by size desc limit 30;


seems like after just a year of HA there is sufficient "long term" statistics 

so basically the tables are 
 1. states / state_attributes
 2. short term statistics - (5-min average/max/min for normal history-graphs)
 3. long term statistics (hourly average/max/min or state for long term storage 
    - reporting through Statistics-card/Statistics-graph-card, HACS-History explorer card (with statistics-settings), or HACS-Apex-chart-card (with statistics-settings

PS; the ix-lines are all Indexes


<img width="295" alt="image" src="https://user-images.githubusercontent.com/96014323/218283395-ec7db51f-8794-4b03-bb2f-6b55bdb8dcd2.png">





mariadb-migration tips:
https://community.home-assistant.io/t/migrating-home-assistant-database-from-sqlite-to-mariadb/96895/126