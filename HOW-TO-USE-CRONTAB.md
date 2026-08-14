# CRONTAB using RMAN Tool

Crontab is a Linux utility used to schedule commands or scripts to run automatically at specified times.

Oracle DBAs commonly use it for database backups, monitoring scripts, archive-log checks, cleanup jobs, and health checks

## STEP BY STEP

>OPEN DATABASE

>create script vi rmanbkp.sha


export ORACLE_SID=ORCL

export ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_1

export PATH=$ORACLE_HOME/bin

rman target / <EOF

RUN

{

backup database plus archivelog;

}

EOF

:WQ! (SAVE)

> CHMOD 775 rmanbkp.sha

>./rmanbkp.sha (to check backup)

>crontab -e (open new tab)

>* * * * *  (19 7 * * *)/u02/rmanbkp.sha >/u02/output.log  (wq save)

>crontab -l (to check output)

<img width="955" height="420" alt="image" src="https://github.com/user-attachments/assets/1a6df9ca-d24d-4490-9acd-97d91afe748f" />


<img width="752" height="432" alt="image" src="https://github.com/user-attachments/assets/b6d9ea43-b674-42e6-957d-240f789e96a3" />




} 