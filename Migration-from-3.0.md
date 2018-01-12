Setting in ACCTDBSE:
* Database Name: Your mdf file
* Server Name: Location of your server, black for the same server
* isMaster: 1 (for EF_MAIN), 0 for children databases
* Version: 3.0
* MigrateDB: (destination-database)_v4

NEXT STEP:
* exec core.createdb @accountid, @ismigrate=1 or
* exec core.migratedata @accountid