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

  Physical backup are two types of use

### ->cold backup (DATABASE need to down)

.noarchive

 COLD backup OS level of backup

### HOT BACKUP (DATABASE UP& RUNNING)





2.Tool used: RMAN (Recovery Manager) or OS copy (for cold backups).

## 2. Logical backup

. full database

. Tablespace

. Schema

. Table

A logical backup exports database objects instead of copying physical files.

Tool used: Data Pump (expdp/impdp).
