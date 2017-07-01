Export db dump remotely  
mysqldump -h 146.185.66.40 -u root -ppassword imona3 > dum1pfile.sql  

Import db dump remotely  
mysql -h 146.185.66.40 -u root -pkuSdxssikQ imona3 < dum1pfile.sql  
