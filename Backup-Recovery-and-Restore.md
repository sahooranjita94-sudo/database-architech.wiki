# Backup
A backup is a copy of the database that can be used to recover data if it is lost or corrupted.

## Types of Oracle Backups

1. Physical backup        

2. Logical backup

 ## physical backup 

  A physical backup is a copy of the actual database files, such as:

- Datafiles
 
- Control files

- SPFILE/PFILE

- Archived redo logs

- Online redo logs (if required)

  Physical backup usually two methods to use in backup

1. cold backup     2. hot backup

### ->cold backup (DATABASE need to down)

-only restore in cold backup

-no archive mode.

 COLD backup OS level of backup

### HOT BACKUP (DATABASE UP& RUNNING)

-Both restore and recover





## 2. RMAN (Recovery Manager) in Oracle

RMAN (Recovery Manager) is Oracle's built-in utility used to back up, restore, recover, and manage Oracle database backups

-database must up and runnig AND ARCHIVE log enables.


RMAN backup store data in fast_recovery_area 


<img width="485" height="364" alt="image" src="https://github.com/user-attachments/assets/9dbde966-3442-4736-af6c-8917b1af648e" />


### if dont have FRA then data store in oracle_home/dbs


. Takes full and incremental backups

. Supports online (hot) backups

. Restores and recovers database

## views RMAN


->select name,open_mode,log_mode from v$database; (use to check database)

<img width="707" height="520" alt="image" src="https://github.com/user-attachments/assets/a52ff86d-98ce-47ef-92cc-51784cfc0e5c" />


-archive log list;

<img width="630" height="651" alt="image" src="https://github.com/user-attachments/assets/a445ec6f-a3ee-4074-ad0a-822a499386fe" />



->!rman target /

<img width="1067" height="535" alt="image" src="https://github.com/user-attachments/assets/c6d9957c-6646-4ebe-a9b6-58b2e95a18c2" />


-rman>list backup;

-rman>delete backup;

<img width="1340" height="490" alt="image" src="https://github.com/user-attachments/assets/93565d8e-e583-4eac-9295-6775d249268c" />


- rman> backup spfile;

-rman> backup current controlfile;

-rman> backup tablespace tablespace name; (user)

-rman> backup datafile"datafile location'; (/u01/app/oracle/oradata/PROD/user01.dbf)

-rman> backup database plus archivelog; (both database and archive file)

<img width="920" height="677" alt="image" src="https://github.com/user-attachments/assets/c2cb0b13-3556-4bc6-acdb-3083f764cac8" />


<img width="971" height="385" alt="image" src="https://github.com/user-attachments/assets/7d143bed-e5c0-497e-9c43-3b79591bcb4e" />



-rman> backup archive sequence 10;

-rman> backup level 10;



## RMAN Level  0 incremental backup

A Level 0 backup copies all used data blocks in the database. It serves as the foundation for future Level 1 incremental backups.


backup incremental level 0 database;

<img width="1426" height="572" alt="image" src="https://github.com/user-attachments/assets/971bb68e-1c59-439e-a57d-e5b9e5fe112e" />


## level 1

>backup incremental level 1 database;

<img width="1365" height="596" alt="image" src="https://github.com/user-attachments/assets/8266891c-9ea8-4f66-9ef1-6fca25bf4b4b" />


## Cumulative

Cumulative Incremental Backup is a type of RMAN Level 1 incremental backup.

A cumulative backup copies all data blocks that have changed since the last Level 0 backup.

>BACKUP INCREMENTAL LEVEL 1 CUMULATIVE DATABASE;

<img width="1456" height="607" alt="image" src="https://github.com/user-attachments/assets/eca6263a-ff4d-49c7-b7eb-616142024da1" />









## 2. Logical backup

. full database

. Tablespace

. Schema

. Table

A logical backup exports database objects instead of copying physical files.

Tool used: Data Pump (expdp/impdp).



# Restore

Restore is the process of retrieving database files from a backup and copying them back to disk.

Restore is the process of copying backup files (datafiles, control files, or archived logs) from the backup location back to their original or a new location

Restore = Copy backup files back to disk.

## RMAN Restore Command:

RMAN> RESTORE DATABASE;

To check backup;

list backup;

<img width="1477" height="617" alt="image" src="https://github.com/user-attachments/assets/1cd4f749-278d-4244-8138-9d6516ddb7ef" />


delete backup;

<img width="1616" height="432" alt="image" src="https://github.com/user-attachments/assets/075a29e4-72d3-4862-97c5-91ad93d1983d" />

Read backupset and autobackup 

<img width="1102" height="757" alt="image" src="https://github.com/user-attachments/assets/0c2c3d67-682b-4f56-8f24-4a184e16ebb0" />


