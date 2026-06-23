# step by step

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








