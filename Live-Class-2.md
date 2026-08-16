                                                             PERFORMANCE TUNNING


What type of performance issues will get to require performance tunning?
Ans- Long running Query(resource - cpu,memory,disk)
     Memory Optemized (sga max size,pga aggregiate limit, large pool, db_cache, shared pool
     Inefficient sqol queries (index,stat gathering and many more)
     Sessions/processes
     Network optimization
     Storage optimization (iops,asm,datafiles,FRA)
     Redolog file (if size small then log switch more)
     Blocking session/deadlock (ora 060) poor application design
     Full table scan
     
How to generate reports?(AWR,SSH, where are they located?
Ans- $> cd $ORACLE_HOME/rdbms/admin (/u01/app/oracle/product/19.0.0/dbhome_1/rdbms/admin
        awrrpt.sql(Automatic workload repository)
     pwd

login with sql sql> @awrrpt.sql
sql> enter(default format html)
SQL> enter value for num_day: 1
     enter value for begin snap: ..... id time
exit

$> ls -ltrh reportname

same way all the report will be generating
     
     
     