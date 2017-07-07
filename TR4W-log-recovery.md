## TR4W log recovery procedures

* Consider control-J **BACKUP LOG FILENAME**. If possible on different drive 
* Set **BACKUP FREQUENCY** to '1'
* Now, if a failure occurs,_a backup resides in LOGBACKUP_x. Copy this to your log directory and rename/replace
  under filename [contest-name].TRW and restart TR4W program********  

