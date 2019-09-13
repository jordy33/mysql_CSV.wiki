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

create table apn (
  id int auto_increment not null primary key,
  name varchar(256),
  phone varchar(256),
  company varchar(256),
  imei varchar(256),
  apn varchar(256),
  user varchar(256),
  password varchar(256)
);
create table temp_apn (
  name varchar(256),
  phone varchar(256),
  company varchar(256),
  imei varchar(256),
  apn varchar(256),
  user varchar(256),
  password varchar(256)
);

LOAD DATA INFILE '/var/lib/mysql-files/apn.csv'
INTO TABLE temp_apn
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;

delete from temp_apn where LENGTH(imei)=0

insert into apn (name,phone,company,imei,apn,user,password) select name,phone,company,imei,apn,user,password from temp_apn;

4785 Records
```


Monitor Connections
```
show status where `variable_name` = 'Threads_connected';
show processlist;
```

Create a CSV file
```
SELECT imei
FROM imeis
INTO OUTFILE '/var/lib/mysql-files/cp.csv' 
FIELDS TERMINATED BY ',' 
LINES TERMINATED BY '\n';
```