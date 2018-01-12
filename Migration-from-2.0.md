Setting in ACCTDBSE:
* Database Name: Your old-mdf filename
* Server Name: Location of your server, black for the same server
* isMaster: 1
* Version: 2.0
* MigrateDB: (destination-database)_v4

NEXT STEP:
* exec core.createdb @accountid, @ismigrate=1 or
* exec core.migratedata @accountid