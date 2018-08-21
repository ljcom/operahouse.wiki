# Copy structure from oph_core
* go to oph_core database
* `exec [core].[createdb] @accountid, @isDropScript, @isEnc, @isDelTable, @isDropTable, @mirrorServer, @isScriptOnly, @isMigrate, @outputFile, @token, @isdebug`. 
* Example: `exec [core].[createdb] 'pcm' 


# Duplicate another Database
* go to oph_core database
* insert new record in acct. Ensure that you put the existing database at migrateAccount field.


# Update structure of one database to another
* go to oph_core database
* `exec [core].[addModule_v4_copy] '<account>', '<datadb>', '<sourcedb>', <delete_data_or_not>`. 
* Example: `exec [core].[addModule_v4_copy] 'pcmegy', 'pcmegy_data', 'pcm_data', 0`

# Migrate data from older version
### Setting in ACCTDBSE:
* MigrateDB: (source-database)_data and (source-database)_v4
* exec core.createdb @accountid

