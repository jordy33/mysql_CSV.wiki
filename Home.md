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
  imei varchar(256),
  port varchar(256), 
  apn varchar(256),
  user varchar(256),
  password varchar(256)
);
create table temp_a21 (
  imei varchar(256),
  port varchar(256), 
  apn varchar(256),
  user varchar(256),
  password varchar(256)
);

LOAD DATA INFILE '/var/lib/mysql-files/a21.csv'
INTO TABLE temp_apn
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;

delete from temp_apn where LENGTH(imei)=0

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