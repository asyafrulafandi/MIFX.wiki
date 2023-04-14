1. 
* running ubuntu on docker using this link
   https://cloudcone.com/docs/article/how-to-install-docker-on-ubuntu-22-04-20-04/
* Create Stream and Logical Replication using this link
   https://agix.com.au/install-and-configure-postgresql-stream-replication/
   
   note for this question i'm not have experience this task on production because currently i'm using cloud SQL as services.
2. 
  * Daily Backup
       * 30 0 * * * mysqldump --all-databases -uroot -p -hlocalhost > /backups/$(date +%Y%m%d_databases.sql
       * 30 0 * * * find /backup/daily/* -mtime +7 -delete
  *  Weekly Backup
      *  0 1 * * 0 mysqldump --all-databases -uroot -p -hlocalhost > /backups/$(date +%Y%m%d_databases.sql
       * 0 1 * * 0 find /backup/weekly/* -mtime +30 -delete
  *  Monthly Backup
       30 1 1 * * mysqldump --all-databases -uroot -p -hlocalhost > /backups/$(date +%Y%m%d_databases.sql
       30 1 1 * * find /backup/weekly/* -mtime +365 -delete
3. * Replicate from production DB to staging usually using backup restore on schedule as need or backup restore manual depend request to 
      testing.
   * Replication from production to development structure only and only several data on table parameter and sampling data can be restore, to 
      keep security data on productions
4. 
<img width="342" alt="image" src="https://user-images.githubusercontent.com/126308833/231971877-9a3ffaac-4c03-4d13-a84b-8f2f4dd74291.png">

