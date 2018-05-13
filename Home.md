## mysql-backup

### db_backup_runner.pl

A simple way to create (and delete) backups for different databases on your mysql server.

If you operate database servers for your own or for customers you often need to backup databases.
Once if you customers are having more databases, they want to keep backups of different databases for different periods and want to execute backups at different times.

With this script you can do that easily.

At the first run it creates a config file with default values.

The default is used if there is no configuration found for a database.

To perform backups for your databases you only need to install this script, configure the root path and create a folder of with the name of the database similar to the name in your mysql server.

Additionally you set up a cron job which executes the script every minute.

The backup will be performed depending on the values in the configuration file.