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

How to check the opatch version?
[oracle@localhost OPatch]$ ./opatch version
OPatch Version: 12.2.0.1.17


How to check the summary of patche like (when uplied, how many patches applied , and ol)?
[oracle@localhost OPatch]$ ./opatch lsinventory
Oracle Interim Patch Installer version 12.2.0.1.17
Copyright (c) 2026, Oracle Corporation.  All rights reserved.


Oracle Home       : /u01/app/oracle/product/19.0.0/dbhome_1
Central Inventory : /u01/app/oraInventory
   from           : /u01/app/oracle/product/19.0.0/dbhome_1/oraInst.loc
OPatch version    : 12.2.0.1.17
OUI version       : 12.2.0.7.0
Log file location : /u01/app/oracle/product/19.0.0/dbhome_1/cfgtoollogs/opatch/opatch2026-08-23_21-38-20PM_1.log

Lsinventory Output file location : /u01/app/oracle/product/19.0.0/dbhome_1/cfgtoollogs/opatch/lsinv/lsinventory2026-08-23_21-38-20PM.txt

--------------------------------------------------------------------------------
Local Machine Information::
Hostname: localhost
ARU platform id: 226
ARU platform description:: Linux x86-64

Installed Top-level Products (1): 

Oracle Database 19c                                                  19.0.0.0.0
There are 1 products installed in this Oracle Home.


Interim patches (2) :  and many more details, related to ptches.





