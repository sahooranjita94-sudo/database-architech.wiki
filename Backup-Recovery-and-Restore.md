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


RMAN backup store data in fast_recovery_area 


<img width="485" height="364" alt="image" src="https://github.com/user-attachments/assets/9dbde966-3442-4736-af6c-8917b1af648e" />


### if dont have FRA then data store in oracle_home/dbs


. Takes full and incremental backups

. Supports online (hot) backups

. Restores and recovers database

## views RMAN


->select name,open_mode,log_mode from v$database; (use to check database)

->!rman target /

- rman> backup spfile;

-rman> backup current controlfile;

-rman> backup tablespace tablespace name; (user)

-rman> backup datafile"datafile location'; (/u01/app/oracle/oradata/PROD/user01.dbf)

-rman> backup database plus archivelog; (both database and archive file)

-rman> backup archive sequence 10;

-rman> backup level 10;






## 2. Logical backup

. full database

. Tablespace

. Schema

. Table

A logical backup exports database objects instead of copying physical files.

Tool used: Data Pump (expdp/impdp).
