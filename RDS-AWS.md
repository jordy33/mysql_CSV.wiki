IP local: 172.31.25.199

Create user
```
CREATE USER 'gpscontrol'@'%' IDENTIFIED BY 'qazwsxedc';
GRANT ALL ON `%`.* TO gpscontrol@`%`
```

Drop Databases;
```
drop database cygnus;
drop database earth;
drop database jupiter;
drop database mars;
drop database mercury;
drop database orion;
drop database pluton;
drop database sun;
drop database venus;
```
Create databases
```
create database cygnus;
create database earth;
create database jupiter;
create database mars;
create database mercury;
create database orion;
create database pluton;
create database sun;
create database venus;
```

Backup
```
mysqldump -u root -p --all-databases > all_databases.sql
```

Connect to database
```
mysql -h 172.31.25.199 -u root -p
mysql -h 172.31.25.199 -u root -p --one-database cygnus < all_databases.sql
```