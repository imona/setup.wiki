### Windows:
1. open `C:\ProgramData\MySQL\MySQL Server 5.5\mysql.ini`
2. find **[mysqld]** section
3. add `max_allowed_packet = 16M` under **[mysqld]** section
4. save and close
5. restart MySql Server from "View Local Services"  
6. to verify changes:  
  * `mysql> show variables like 'max_allowed_packet'`;

### Linux:
1. open `/etc/my.cnf`
2. find **[mysqld]** section
3. add `max_allowed_packet = 16M` under **[mysqld]** section
4. save and close
5. restart MySql Server: `service mysql restart`  
6. to verify changes:  
  * `mysql> show variables like 'max_allowed_packet'`;