On **my.cnf** (**my.ini** on Windows), add/change the following:  

## Under [mysqld] Section
```
lower_case_table_names = 1  
character-set-server = utf8  
wait_timeout = 36000  
max_allowed_packet = 500M  
max_connections = 10000  
max_connect_errors = 100000  
lock_wait_timeout = 10
# bind-address = 127.0.0.1  # needs to be commented out  
```

## Under [mysql] Section
```
default-character-set = utf8  
```

Then restart mysql service. After restart, connect to mysql from command-line client:  
`mysql -u root -p`  
Execute these two commands one by one:  
`GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY 'password_of_root_user' WITH GRANT OPTION;`  
`FLUSH PRIVILEGES;`  


## Create Default DB
```
name: imona3  
character set: utf8  
collation: utf8_general_ci  
```