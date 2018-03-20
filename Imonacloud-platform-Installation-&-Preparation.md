ImonaCloud platform installation on Ubuntu 12.04 LTS, using Oracle JDK 8 & Apache Tomcat 7  

### 1. Operating System Preparation

To add the default package repositories of **Ubuntu 12.04 LTS**, add the following to the **sources.list** file:

`nano /etc/apt/sources.list`

```
#############################################################
################### OFFICIAL UBUNTU REPOS ###################
#############################################################

###### Ubuntu Main Repos
deb http://tr.archive.ubuntu.com/ubuntu/ precise main restricted universe multiverse 
deb-src http://tr.archive.ubuntu.com/ubuntu/ precise main restricted universe multiverse 

###### Ubuntu Update Repos
deb http://tr.archive.ubuntu.com/ubuntu/ precise-security main restricted universe multiverse 
deb http://tr.archive.ubuntu.com/ubuntu/ precise-updates main restricted universe multiverse 
deb-src http://tr.archive.ubuntu.com/ubuntu/ precise-security main restricted universe multiverse 
deb-src http://tr.archive.ubuntu.com/ubuntu/ precise-updates main restricted universe multiverse 
```

Save the file and exit.

Run:
`apt-get update`

Upgrade the system before anything else:
`apt-get -y upgrade`


Enable automatic security updates for system (Optional, but recommended):

`apt-get install -y unattended-upgrades`

`dpkg-reconfigure -plow unattended-upgrades`

This will not update packages, it will just get the security updates. Therefore it is safe for production environments.

Reboot the system before continuing:

`reboot`

### 2. Adding Oracle Java JDK repository and installing JVM

`apt-get install -y python-software-properties`

`add-apt-repository -y ppa:webupd8team/java`

`apt-get update`

To accept licence automatically (for non-interactive install), first run this command:

`echo oracle-java8-installer shared/accepted-oracle-license-v1-1 select true | sudo /usr/bin/debconf-set-selections`

Then install JDK:

`apt-get install -y oracle-java8-installer`

Check Java version:

`java -version`

You should see **HotSpot(TM)** keyword.

If another thing comes up, use the following command to change default JDK to Oracle:

`update-java-alternatives -s java-8-oracle`

To set default environment variables such as **JAVA_HOME**, install following package:

`apt-get install -y oracle-java8-set-default`

After logging out and in again to the server, use following command to check if environment variables are set:

`echo $JAVA_HOME`

### 3. Installing Tomcat 7

To install tomcat, simply run the following command:

`apt-get install -y tomcat7`

To set the **JAVA_HOME** path to Tomcat, use following command to see current **JAVA_HOME**:

`echo $JAVA_HOME`

It will probably be something like
**/usr/lib/jvm/java-8-oracle**

To set this to tomcat configuration, use following command:

``echo "JAVA_HOME=`echo $JAVA_HOME`" >> /etc/default/tomcat7``

Disable session persistence between tomcat restarts to avoid serialization exceptions on restarts:

`nano /var/lib/tomcat7/conf/context.xml`

Find and uncomment the block:
```
<!-- Uncomment this to disable session persistence across Tomcat restarts -$
<!--
<Manager pathname="" />
-->
```
Try to check if Tomcat can be started and stopped successfully:

`service tomcat7 restart`

Open the following URL  
**http://\<ip_address\>:8080/**  
in your browser to check if it is working.

If it is working, you can remove that root page. To do so, use the following command:

`rm -r /var/lib/tomcat7/webapps/ROOT/`

### 4. Setting up the platform

Put your **setenv.sh** file which contain Java command line arguments for tomcat under
`/usr/share/tomcat7/bin/`

Make it executable:
`chmod +x /usr/share/tomcat7/bin/setenv.sh`

Put the .war files under
**/var/lib/tomcat7/webapps/**

If a load balancer is used, configure tomcat for **AJP**:

`nano /var/lib/tomcat7/conf/server.xml`

Uncomment

`<Connector port="8009" protocol="AJP/1.3" redirectPort="8443" />`

Give a specific port. It should be different from other tomcat instances because load balancer cannot use the same port to communicate with more than one servers.

Find the tag:

`<Engine name="Catalina" defaultHost="localhost">`

and add a **jvmRoute** name to support sticky sessions. Change it so something like:

`<Engine name="Catalina" defaultHost="localhost" jvmRoute="tomcat1">`

You will use this name on load balancer configuration.

(Re)start tomcat to trigger the deployment and to apply configuration changes:

`service tomcat7 restart`

Go to the following url on your browser to check if it is running:

**http://\<ip_address\>/\<war_file_name\>/**

### 5. Logging Configuration

Tomcat runs under the user "tomcat7" and the group "tomcat7". This user's home directory is under
**/usr/share/tomcat7**

To check anyway, use the following command:

`echo ~tomcat7`

So the platform logs will be created here, under "logs" folder. But tomcat7 user does not have write permission to this directory, so create the logs folder and change its owner. 

`mkdir -p /usr/share/tomcat7/logs`

`cd /usr/share/tomcat7/`

`chown -R tomcat7:tomcat7 logs/`


(Optional) If you want to access them under **/root/**, use the following commands:

`cd`

`ln -s /usr/share/tomcat7/logs`