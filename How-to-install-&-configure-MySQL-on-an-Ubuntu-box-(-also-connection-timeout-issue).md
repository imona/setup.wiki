Install MySQL server:  
`sudo apt-get install mysql-server`

Edit MySQL configuration for enabling remote access:  
1) Type `vi /etc/mysql/my.cnf` to open it for editing (alternatively you can use nano for simpler editing).  

2) Hit 'i' key to enter editing mode.  

3) Comment out the line that writes `bind-address = 127.0.0.1` by putting a `#` in the beginning of the line.  

4) Add `character-set-server = utf8` line under [mysqld] section to change the default character set for server. Also add `lower_case_table_names = 1` under [mysqld] section. Then add `default-character-set = utf8` under [mysql] section.  

5) Add `max_allowed_packet=500M` line under [mysqld] section to change the maximum allowed packet size that the server can handle in a single query. This is needed for uploading large-sized documents to DB.  

6) Set **max_connections** to some big value under [mysqld] section, e.g. `max_connections = 10000`

7) Press **ESC** key and type `ZZ` in order to save and exit vi.  

8) Open up MySQL console by typing: `mysql -u root -p mysql`  

9) Type `GRANT ALL ON *.* TO 'root'@'%' IDENTIFIED BY 'password';` (if this doesn't work, try GRANT ALL ON imona3.* TO 'root'@'%' IDENTIFIED BY 'password';)  

10) Type `exit` to quit.   


In order to overcome the case sensitivity problem that occurs when MySQL is run on a linux box, add `lower_case_table_names=1` to [mysqld] section of the **/etc/mysql/my.cnf** file and then restart the MySQL server.


For restarting the MySQL server: `sudo service mysql restart`

# Connection Timeout with MySQL Database


You notice the following error in your logs and DB operations timeout after period of inactivity:

The last packet successfully received from the server was XXX milliseconds ago.  The last packet sent successfully to the server was 0 milliseconds ago.
## Cause

This problem is caused due to MySQL server closing due to activity, but application doesn't know about this and tries to perform database operations on a closed connection.


Write the parameter in my.cnf :    **wait_timeout = XXX**  (i.e. 36000 seconds= 10hour)

# Lock Wait Timeout with MySQL Database

Lock wait timeout must be set to handle metadata lock exceptions.

Add `lock_wait_timeout = 10` line under [mysqld]
