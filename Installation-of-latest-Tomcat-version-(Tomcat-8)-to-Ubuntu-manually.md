1. Change into **/opt/** directory.

1. Download latest tomcat from [this link](https://tomcat.apache.org/download-80.cgi). Download the .tar.gz version. For example:  
`# wget http://www.eu.apache.org/dist/tomcat/tomcat-8/v8.0.5/bin/apache-tomcat-8.0.5.tar.gz`

2. Extract it  
`# tar xvzf /opt/apache-tomcat-8.0.5.tar.gz -C /opt/`  
Then remove the compressed file:  
`# rm tar xvzf /opt/apache-tomcat-8.0.5.tar.gz`

3. Create a seperate user for tomcat:  
`# adduser tomcat8`  
Set a password, leave other details blank. This will create the user `tomcat8` and the group `tomcat8`.

4. Change owner of the tomcat directory, owner user as **root** and group as **tomcat8**:  
`# chown -R root:tomcat8 /opt/apache-tomcat-8.0.5/`

5. Group must have read permission for all files in tomcat directory. Use the following command:  
`# chmod -R g+r /opt/apache-tomcat-8.0.5/`

6. The directories **logs**, **temp**, **webapps** and **work** should be owned by tomcat8 user. So, use the following commands:  
`# chown -R tomcat8:tomcat8 /opt/apache-tomcat-8.0.5/logs/`  
`# chown -R tomcat8:tomcat8 /opt/apache-tomcat-8.0.5/temp/`  
`# chown -R tomcat8:tomcat8 /opt/apache-tomcat-8.0.5/webapps/`  
`# chown -R tomcat8:tomcat8 /opt/apache-tomcat-8.0.5/work/`  
`# chown -R tomcat8:tomcat8 /opt/apache-tomcat-8.0.5/conf/`  

8. Remove existing webapps:  
`# rm -r /opt/apache-tomcat-8.0.5/webapps/*`

9. Put your web apps under **webapps** directory, then change their owner to tomcat8:tomcat8. For example:  
`# chown tomcat8:tomcat8 *.war`

10. Done. You will stop and start tomcat using the following commands by **root** user:  
`su -c "/opt/apache-tomcat-8.0.5/bin/startup.sh" tomcat8`  
`su -c "/opt/apache-tomcat-8.0.5/bin/shutdown.sh" tomcat8`

#### Configuration
1. To disable session persistence across Tomcat restarts:  
`# nano /opt/apache-tomcat-8.0.5/conf/context.xml`

Find and uncomment the block:
```
<!-- Uncomment this to disable session persistence across Tomcat restarts -->
    <!--
    <Manager pathname="" />
    -->
```

Save and exit.

### Set Url encoding to utf8 on tomcat
http://struts.apache.org/release/2.0.x/docs/how-to-support-utf-8-uriencoding-with-tomcat.html