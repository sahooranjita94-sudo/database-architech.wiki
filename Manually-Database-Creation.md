# create instance step by step

## 1. It stores important database startup and authentication files such as:

 spfile<SID>.ora – Server Parameter File

 init<SID>.ora – Parameter File (PFILE)

 orapw<SID> – Password File



<img width="765" height="276" alt="image" src="https://github.com/user-attachments/assets/31ce7028-9491-4247-a8d1-bc822c5c36ee" />


 ## 2. Create manual database
 
 cat /etc/oratab

 vi /etc/oratab

##  3. set environment

 . oraenv

  prodm

## 4.create pfile

vi initprodm.ora

copy old pfile to paste inside new pfile



 db_name='ORCL'(put new sid name)

memory_target=1G

processes = 150

audit_file_dest='<ORACLE_BASE>(/u01/app/oracle)/admin/orcl/adump'

audit_trail ='db'

db_block_size=8192

db_domain=''(sid name)

db_recovery_file_dest='<ORACLE_BASE>(/u01/app/oracle)/fast_recovery_area'

db_recovery_file_dest_size=2G

diagnostic_dest='<ORACLE_BASE>'(/u01/app/oracle)

dispatchers='(PROTOCOL=TCP) (SERVICE=ORCLXDB)'

open_cursors=300 

remote_login_passwordfile='EXCLUSIVE'

undo_tablespace='UNDOTBS1'

control_files ='/u01/app/oracle/oradata/PRODM/control01.ctl',/u01/app/oracle/fast_recovery_area/PRODM/control02.ctl'

compatible ='19.0.0'

cat initprodm.ora

<img width="1367" height="487" alt="image" src="https://github.com/user-attachments/assets/df0075cc-4bc0-483e-ab11-e456b3378f14" />

 ## 5.create adump file,control file,password file

mkdir -p /u01/app/oracle/admin/orcl/adump

mkdir -p /u01/app/oracle/oradata/PRODM

mkdir -p /u01/app/oracle/fast_recovery_area/PRODM

cp orapwprod orapwprodm

<img width="1167" height="806" alt="Screenshot 2026-06-23 163401" src="https://github.com/user-attachments/assets/b102321e-b478-4c64-b2b8-bdfe1d83ca34" />

## 7.sqlplus / as sysdba

startup nomount

<img width="993" height="375" alt="Screenshot 2026-06-23 163948" src="https://github.com/user-attachments/assets/68eff0c1-1ccb-4497-8adc-a25301916ed2" />

## create database 

## vi createdbprodm.sql 

CREATE DATABASE prodm

   USER SYS IDENTIFIED BY sys_password
   USER SYSTEM IDENTIFIED BY system_password
   LOGFILE GROUP 1 ('/u01/app/oracle/oradata/PRODM/redo01.log') SIZE 200M,
           GROUP 2 ('/u01/app/oracle/oradata/PRODM/redo02.log') SIZE 200M,
           GROUP 3 ('/u01/app/oracle/oradata/PRODM/redo03.log') SIZE 200M
   MAXLOGFILES 5
   MAXLOGMEMBERS 5
   MAXLOGHISTORY 1
   MAXDATAFILES 100
   CHARACTER SET US7ASCII
   NATIONAL CHARACTER SET AL16UTF16
   EXTENT MANAGEMENT LOCAL
   DATAFILE '/u01/app/oracle/oradata/PRODM/system01.dbf' SIZE 325M REUSE
   SYSAUX DATAFILE '/u01/app/oracle/oradata/PRODM/sysaux01.dbf' SIZE 325M REUSE
   DEFAULT TABLESPACE users
      DATAFILE '/u01/app/oracle/oradata/PRODM/users01.dbf'
      SIZE 500M REUSE AUTOEXTEND ON MAXSIZE UNLIMITED
   DEFAULT TEMPORARY TABLESPACE tempts1
      TEMPFILE '/u01/app/oracle/oradata/PRODM/temp01.dbf'
      SIZE 20M REUSE
   UNDO TABLESPACE UNDOTBS1
      DATAFILE '/u01/app/oracle/oradata/PRODM/undotbs01.dbf'
      SIZE 200M REUSE AUTOEXTEND ON MAXSIZE UNLIMITED;
## cat createdbprodn.sql
  
<img width="871" height="362" alt="image" src="https://github.com/user-attachments/assets/7da278f5-7591-4af3-b6c0-64fc12958576" />


### chmod 775 createdbprodn.sql

### pwd
  @/u01/app/oracle/product/19.0.0/dbhome_1/dbs/createdbprodn.sql

### shut immediate:


### . oraenv

### prodn

### sqlplus / as sysdba

###  startup nomount;

### @/u01/app/oracle/product/19.0.0/dbhome_1/dbs/createdbprodn.sql
 
<img width="842" height="420" alt="Screenshot 2026-07-03 232336" src="https://github.com/user-attachments/assets/5e29ddbc-d924-4b21-bfe8-6ed239c2856a" />


### @?/rdbms/admin/catalog.sql

<img width="1018" height="766" alt="Screenshot 2026-07-04 011503" src="https://github.com/user-attachments/assets/967e42dc-2852-4d29-a750-ca13dffaa4bd" />

### @?/rdbms/admin/catproc.sql











