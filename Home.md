MySQL import CSV

Important!!!

The CSV file must have all the string fields between quotes (")


SHOW VARIABLES LIKE "secure_file_priv";

```
+------------------+-----------------------+
| Variable_name    | Value                 |
+------------------+-----------------------+
| secure_file_priv | /var/lib/mysql-files/ |
+------------------+-----------------------+

create table a21 (
  id int auto_increment not null primary key,
  imei varchar(255),
  port varchar(255), 
  apn varchar(255),
  user varchar(255),
  password varchar(255)
);
create table temp_a21 (
  imei varchar(255),
  port varchar(255), 
  apn varchar(255),
  user varchar(255),
  password varchar(255)
);

LOAD DATA INFILE '/var/lib/mysql-files/a21.csv'
INTO TABLE temp_a21
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;

insert into a21 (imei,port,apn,user,password) select imei,port,apn,user,password from temp_a21;

4785 Records
```


Monitor MySQL Connections
```
show status where `variable_name` = 'Threads_connected';
show processlist;
```

OUPUT a CSV file
```
SELECT imei
FROM imeis
INTO OUTFILE '/var/lib/mysql-files/cp.csv' 
FIELDS TERMINATED BY ',' 
LINES TERMINATED BY '\n';
```
### Get records from tables

SELECT table_name, table_rows
   ->FROM INFORMATION_SCHEMA.TABLES
   ->WHERE TABLE_SCHEMA = 'mercury';