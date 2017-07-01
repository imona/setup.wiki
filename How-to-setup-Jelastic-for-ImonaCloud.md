GERMANY  

ImonaCloud URL: http://imonabeta.jelastic.dogado.eu/  
Dashboard URL: https://app.jelastic.dogado.eu/  
Login: info@imona.com.tr  
Password: imona9602  

phpMyAdmin web administration interface  
Access URL: http://mysql-imonabeta.jelastic.dogado.eu  
Login : root  
Password : i6xoVbnsjn  


Your Jelastic dashboard login is: info@imona.com.tr
Your Jelastic password is: 9PPN7rTuzy


**********************************************************  
RUSSIA   

jelastic russia  
https://app.j.rsnx.ru/  
Login: info@imona.com.tr  
Password: imona9602  

Access URL: http://mysql-imonacloud.j.rsnx.ru  
Login : root  
Password : sOmJGzeQTv  

**********************************************************  

You should do the following before launching the platform  
* login to mysql phpAdmin, create imona3 with utf-8 collation  
* copy hibernate.properties under classpath, edit imona.host, jdbc.url and hibernate.connection.url parameters  
e.g.   
hibernate.connection.url=jdbc:mysql://mysql-imonabeta.jelastic.dogado.eu/imona3  
imona.host=imonacloud.jelastic.dogado.eu  

* mysql -> config, under etc/my.cnf  
put  
lower_case_table_names=1  

* configuring newrelic  
copy newrelic folder under home folder  
copy the following line under server/variables.conf  
-javaagent:/opt/tomcat/temp/newrelic/newrelic.jar  

* restart tomcat  