# How to restore SPFILE step by step

> . Oraenv
> prod
> sqlplus / as sysdba

>startup

Go to RMAN tool

> !rman target /

>Startup nomount;

>to check archive mode

* Archive log list;

*Show parameter reco;

*List backup;

>backup database plus archivelog;

<img width="947" height="672" alt="image" src="https://github.com/user-attachments/assets/c0714a53-3fed-4e08-8707-2ee10d6cf86a" />


>shutdown immediate;

*Go to $ORACLE_HOME/dbs to check spfile

then remove spfile from the location

<img width="732" height="610" alt="image" src="https://github.com/user-attachments/assets/9cc2f4a4-306e-41df-b315-069de82cd12e" />


>then start up using RMAN tool

(restore spfile from 'backuplocation')

* restore spfile from'/u01/app/oracle/fast_recovery_area/PROD/autobackup/2026_07_29/o1_mf_s_1239879877_o6m47ftw_.bkp';

> after shutdown rman

> then startup database using restore spfile from the location.

<img width="1355" height="712" alt="image" src="https://github.com/user-attachments/assets/40c79f28-15ec-42ff-bd73-530f95bcd99f" />



