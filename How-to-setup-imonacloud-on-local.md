## Prerequisites

Installation files, maven repository and .db properties file can be found on test machine and office USB

Install following software

- jdk-8u25-windows-x64
- mysql-5.5.41-winx64
- ideaIU-14.0.1
- apache-maven-3.2.3
- apache-tomcat-8.0.15-windows-x64
- navicat111_premium_en_x64
- Git-1.9.5-preview20141217

Setup M2_HOME and JAVA_HOME environment variables

Add %M2_HOME%\bin and %JAVA_HOME%\bin to System Path variable

Copy maven repository to C:\Users\<username>\.m2\repository 

## Database Configuration

Stop mysql server

Set username as "root". Set password as "password"

Make following changes to my.ini

```javascript 
[mysqld]
character-set-server = utf8 
lower_case_table_names = 1 
max_allowed_packet = 500M 
max_connections = 10000 
[mysql]
character-set = utf8 
```
Start mysql server

Put .imona-db.properties to C:\Users\<username>

Open Navicat

Create new connection

```javascript 
Connection name: LOCALHOST - IMONA
Host Name / IP Address : localhost
Port : 3306
User Name : root
Password : password
```
Create new database
```javascript 
Database Name: imona3
Character Set : utf8 -- UTF-8 Unicode
Collation : utf8_general_ci
```

## Platform Configuration

Open Git Bash

Dir to the local directory that the project will be cloned, that is usually C:/imonacloud

Run ```git clone https://github.com/bahadirodevci/imonacloud```

Open IntellijIdea

Open project imona-base under imonacloud directory.

Import maven projects

Run ```mvn clean``` and ```mvn package``` for imona-base

Create new run configuration 
```javascript 
Configuration: Tomcat Local Server
Name: platform
Application Server: Tomcat 8.0.15
Open Browser URL: http://localhost:8080/platform?autoLogin=true
VM Options: -XX:PermSize=250m -XX:MaxPermSize=500m -Dappender=STDOUT -Drootlevel=ERROR -Dlogin.username=<username> -Dlogin.password=<password> -Duser.language=en -Duser.country=US
HTTP Port: 8080
JMX Port: 1099
Deployment Artifact: imona-explorer:war exploded
Application context: /platform
```

Run platform

## Appstore Configuration

Open Git Bash

Dir to the local directory that the project will be cloned, that is usually C:/imonacloud

Run ```git clone https://github.com/bahadirodevci/imonacloud-appstore```

Open IntellijIdea

Open project appStore-base under imonacloud-appstore directory.

Import maven projects

Run ```mvn clean``` and ```mvn package``` for appStore-base

Create new run configuration 
```javascript 
Configuration: Tomcat Local Server
Name: appstore
Application Server: Tomcat 8.0.15
Open Browser URL: http://localhost:8079/store/
VM Options: -Dmy.env=DEV -Dappender=STDOUT -Drootlevel=DEBUG
HTTP Port: 8079
JMX Port: 1098
Deployment Artifact: appStore-explorer:war exploded
Application context: /store
```
Register a new user with your credentials specified in platform VM parameters to auto login to platform without running appstore