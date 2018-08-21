# Migrate data from older version
### Setting in ACCTDBSE:
* MigrateDB: (source-database)_data and (source-database)_v4
* exec core.createdb @accountid

# Update structure of one database to another
* go to oph_core database
* `exec [core].[addModule_v4_copy] '<account>', '<datadb>', '<sourcedb>', <delete_data_or_not>`. 
Example: `exec [core].[addModule_v4_copy] 'pcmegy', 'pcmegy_data', 'pcm_data', 0`
