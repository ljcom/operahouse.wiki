# Copy structure from oph_core
* go to oph_core database
* `exec [core].[createdb] @accountid, @isDropScript, @isEnc, @isDelTable, @isDropTable, @mirrorServer, @isScriptOnly, @isMigrate, @outputFile, @token, @isdebug`. 
* Example: `exec [core].[createdb] 'pcm' 


# Duplicate another Database
* go to oph_core database
* insert new record in acct. Ensure that you put the existing database at migrateAccount field.


# Update structure of one database to another
* go to oph_core database
* set in acctinfo, infokey=copyFrom, infoValue=source_database
* set in acctinfo, infokey=copyExclude, infoValue=tablelist (delimeter with *)
* `exec [core].copyModule [account]`


# Migration
## Migration from 3.0
Setting in ACCTDBSE:
* Database Name: Your mdf file
* Server Name: Location of your server, black for the same server
* isMaster: 1 (for EF_MAIN), 0 for children databases
* Version: 3.0
* MigrateDB: (destination-database)_v4

NEXT STEP:
* `exec core.createdb @accountid, @ismigrate=1` or
* `exec core.migratedata @accountid`

## Migration from 2.1
Setting in ACCTDBSE:
* Database Name: Your old-mdf filename
* Server Name: Location of your server, black for the same server
* isMaster: 1
* Version: 2.0
* MigrateDB: (destination-database)_v4

NEXT STEP:
* exec core.createdb @accountid, @ismigrate=1 or
* exec core.migratedata @accountid

## Migration from 2.0
Setting in ACCTDBSE:
* Database Name: Your old-mdf filename
* Server Name: Location of your server, black for the same server
* isMaster: 1
* Version: 2.0
* MigrateDB: (destination-database)_v4

NEXT STEP:
* exec core.createdb @accountid, @ismigrate=1 or
* exec core.migratedata @accountid