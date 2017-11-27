SQL Server 2014:  
We Installed the Developer edition:  
https://www.microsoft.com/en-us/sql-server/sql-server-downloads
 
 
After logging using Windows Authentication, right click on the server name to open the server properties and change the setting as the following image:  
  
[[mssql_1.png]]

 
Set the password for the sa user:  
  
[[mssql_2.PNG]]

 
Edit the status as the following image:  
  
[[mssql_3.PNG]]

 
Enable TCP/IP protocol from Sql Server Configuration Manager:  
    
[[mssql_4.PNG]]
- from the same screen go to "IP ADDRESS" tab and go to "all" section and set the TCP/IP port 1433 

Make sure that you have the correct server collation, Otherwise you should run the following command:
```
Setup /QUIET /ACTION=REBUILDDATABASE /INSTANCENAME=[InstanceName] /SQLSYSADMINACCOUNTS=[your Windows username] /SAPWD= [your password] /SQLCOLLATION="SQL_Latin1_General_CP1_CI_AS"
```
Check the following link for more information:  
https://docs.microsoft.com/en-us/sql/relational-databases/collations/set-or-change-the-server-collation
