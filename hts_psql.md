### Dump table to multiple table and zip it:
* pg_dump -U sandbox -d sandbox -t ats_raw_data | gzip | split -b 5G - myraw.pgsql
* https://tecadmin.net/backup-and-restore-database-in-postgresql/