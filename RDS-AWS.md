IP local: 172.31.25.199

mysql -h 172.31.25.199 -u root -p

Create user
```
CREATE USER 'gpscontrol'@'%' IDENTIFIED BY 'qazwsxedc';
GRANT ALL ON `cygnus`.* TO gpscontrol@`%`;
GRANT ALL ON `jupiter`.* TO gpscontrol@`%`;
GRANT ALL ON `sun`.* TO gpscontrol@`%`;
GRANT ALL ON `earth`.* TO gpscontrol@`%`;
GRANT ALL ON `mars`.* TO gpscontrol@`%`;
GRANT ALL ON `mercury`.* TO gpscontrol@`%`;
GRANT ALL ON `orion`.* TO gpscontrol@`%`;
GRANT ALL ON `pluton`.* TO gpscontrol@`%`;
GRANT ALL ON `venus`.* TO gpscontrol@`%`;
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
mysql -h 172.31.25.199 -u root -p --one-database cygnus < all_databases.sql;
mysql -h 172.31.25.199 -u root -p --one-database earth < all_databases.sql;
mysql -h 172.31.25.199 -u root -p --one-database jupiter < all_databases.sql;
mysql -h 172.31.25.199 -u root -p --one-database mars < all_databases.sql;
mysql -h 172.31.25.199 -u root -p --one-database mercury < all_databases.sql;
mysql -h 172.31.25.199 -u root -p --one-database orion < all_databases.sql;
mysql -h 172.31.25.199 -u root -p --one-database pluton < all_databases.sql;
mysql -h 172.31.25.199 -u root -p --one-database sun < all_databases.sql;
mysql -h 172.31.25.199 -u root -p --one-database venus < all_databases.sql;
```
Deactivate local mysql
```
sudo service mysql stop
```
Deactivate start
```
sudo vim /etc/init/mysql.conf
```

Comment out the start on line near the top of the file, the start on might be spread across two lines, so comment out both. (comment adding # at the beginning)