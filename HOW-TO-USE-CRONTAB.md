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






## crontab backup in expdp

<img width="747" height="692" alt="image" src="https://github.com/user-attachments/assets/88451012-8f13-49b4-a3ac-fd493111e845" />

<img width="828" height="407" alt="image" src="https://github.com/user-attachments/assets/fc6e3e0f-2428-4294-9cc5-21a9bf3801aa" />

<img width="726" height="253" alt="image" src="https://github.com/user-attachments/assets/62ba2ba0-2d37-4b91-acea-8ba30d50077c" />

