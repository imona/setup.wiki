This is a mysql database dump bash script, tested on Ubuntu 12.04:
```bash
#!/bin/bash

keep_for_days=30
path="/root/db_backups"
db_user="root"
db_password="password"
dbs=( "imona3" "61442ae6d5754018989bd329f7f59a5d" "d6cf8d3612074e42977f4be7cac5dc78" )

DATE=`date +%Y-%m-%d`

# first, remove existing files of that date
rm -r ${path}/${DATE}_*

sqls=()
for i in "${dbs[@]}"
do
        file=${path}/${DATE}_${i}_dump.sql
        mysqldump -u ${db_user} -p${db_password} ${i} > ${file}
        sqls+=(${file})
done

# zip the created files
printf -v file_list "%s " "${sqls[@]}"
file_list=${file_list%?}
zip -j -q -9 ${path}/${DATE}_dumps ${file_list}

rm ${file_list}

# remove files older than 30 days
find ${path}/* -mtime +${keep_for_days} -exec rm {} \;
```

Change the variables as your needs.  
Save the script to a file with **.sh** extension.  
Make it executable: `chmod +x script.sh`  
Then script can be added as cron job to run every day like:  
`crontab -e`  
Add a line such as:  
`00 00 * * * sh /path/to/script/script.sh`  

Save and exit.