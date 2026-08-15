Monitoring of File system:- OPC user -Is a super user if a service is hosted on cloud
                            EC2 user - Is a super user if a service is hosted on AWS environment.

what is the command to check file system from os prompt?
$>  df -h

If you are monitoring filesystem which one you focus more? (all are imp if reaching threadsold)
$> /(mount point)
   u01 (Database binary/Database)

what is the difference between oracle base & oracle home?



Benefit of root.sh file if we do not make what will happen?



if u01(mount point reaching the thredsold(50GB/49GB) then what we will do?
Ans- if nothing have to delete then we have to ask storage team to add storage.
     We can do housekeeping to delete unwanted data.
     u01 -- du -sh *  -- cd app -- ls -ltrh -- app/oracle/diag/rdbms/prod/prod/trace/ --- trc/trm files(these are the very details files of any error) 
     delete trc/trm files (keeping 2 day)  -mtime -exec
    Grid-  /Alert(directory) --  delete all .xml files except (log.xml) 


How to check directories and files size?
$>  du -sh *


FAST RECOVERY AREA monitoring?
Ans - FRA stores the archive log files.

How to check archive log location?
Ans - show parameter recover.
If no space in archive log dest size then db will hung.

How to check the size and space of FRA?
Ans - v$recovery_file_dest

If archive log is reaching to 100%, what will be the steps?
Ans -   1st will delete the older archive log - rman> delete archivelog until time 'sysdate_1';
        Increase the size db_recovery_file_dest_size
        change the location of archive log file
        Ask the storage team to add storage(if no space in allocated)
Forcefully delete archivelog - rman> delete noprompt force archivelog until time 'sysdatep-12/24';


How you can check what is the location of alert log file?
SQL> v$diag_info

$> find /u01 -name alert*.log


How to monitor tablespaces?
Ans- check the utilisation if its reaching thredsole than (DBA_TABLESPACE_USAGE_METRICS) - dba_objects
resize the dartafile  
or add datafile 
make sure it's not a big file (DBA_TABLESPACES)

How to check datqafiles?
Ans -  dba_data_files

What is the main purpose of flashback?
Ans- the main purpose of flashback is to create guaranteed restore point.

What is the default undu retention value?
Ans - 900



