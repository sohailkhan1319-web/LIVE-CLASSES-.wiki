                                                                       4th CLASS


How to check the versionn of database?
SQl> select * from v$version;

How to check more details of patch and version details?
$> $ORACLE_HOME/OPatch/opatch lsinv | grep desc

Now you will see the details of patch number and date of patch release (190416)/yy/mm/dd.
Oracle release every quaterly patch - Jan - April - July - Oct
19.3 RU - 19 is s/f version
           3  is release version
So after every quarter it goes like - 19.3 - 19.4 - 19.5 .......


