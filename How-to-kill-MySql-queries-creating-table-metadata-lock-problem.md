`SHOW ENGINE INNODB STATUS;`  
sorgusundan donen status kolonundaki text icerisinde TRANSACTIONS kismina gidip lock yaratan thread id 'leri bulunur

Diger bir olanak da  
`show processlist;`  
sorgusundan donen, ilgili orgid 'de halen takili gozuken transaction'lar

`kill "threadid";`  
komutu ile sorunlu sorgular oldurulebilir
