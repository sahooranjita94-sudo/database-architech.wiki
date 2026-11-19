# Create pfile from spfile to location '/home/oracle/init<sid.ora>

**CREATE PFILE='/home/oracle/initprod.ora' FROM SPFILE;**

<img width="727" height="451" alt="image" src="https://github.com/user-attachments/assets/8806ed51-89fe-4f99-9f91-9384c86c1e9b" />

<img width="612" height="282" alt="image" src="https://github.com/user-attachments/assets/ff8ffc8c-6601-4f8d-b899-8748ce69cbfe" />

# Create password file with sys password as oracle1

**orapwd file=$ORACLE_HOME/dbs/orapwprod password=oracle1 entries=10 force=y**

<img width="622" height="196" alt="image" src="https://github.com/user-attachments/assets/c514e48c-8e1a-44e0-ae6f-b4c7edc2eb5f" />

# Create parameterfile in different location /u01 & start the DB to up and running condition.

**CREATE PFILE='/u01/initprod.ora' FROM SPFILE;**

SHUTDOWN IMMEDIATE;




STARTUP PFILE='/u01/initprod.ora';

<img width="617" height="582" alt="image" src="https://github.com/user-attachments/assets/1e6b9cf6-bbb1-4e3e-b669-e2eff7ecd4ee" />



# How to check all parameters associated with database?

**SHOW PARAMETER**

<img width="617" height="657" alt="image" src="https://github.com/user-attachments/assets/fa1d56d9-efa3-45bb-b431-a6cd6b12e936" />

SELECT NAME, VALUE FROM V$PARAMETER ORDER BY NAME;

<img width="582" height="497" alt="image" src="https://github.com/user-attachments/assets/94c61565-c9b0-466f-a708-67d55deee14a" />

# How to change specific parameters with Scope=both/spfile/memory?

**SHOW PARAMETER open_cursors;**

ALTER SYSTEM SET open_cursors = 500 SCOPE = BOTH;

same command use ,just change in SCOPE=SPFILE AND SCOPE=MEMORY

<img width="563" height="255" alt="image" src="https://github.com/user-attachments/assets/02126ee7-eb26-45e0-aaaf-b36fcf646f62" />

<img width="577" height="387" alt="image" src="https://github.com/user-attachments/assets/ec9997c4-c133-465f-99c2-b2bb5932b8e9" />

# How to check which parameter files required DB bounce for the changes to get reflected?

* IMMEDIATE - Can be changed immediately

* DEFERRED -Change applies to new sessions / REQUIRED DB BOUNCE

* FALSE	-Not dynamically modifiable

**SELECT NAME, ISSYS_MODIFIABLE FROM V$PARAMETER ORDER BY NAME;**


<img width="477" height="526" alt="image" src="https://github.com/user-attachments/assets/23fa534f-c8d8-47cd-a52a-abcee8ad40e4" />


# How to check which parameter files which can be change dynamically


SELECT NAME, VALUE, ISSYS_MODIFIABLE FROM V$PARAMETER WHERE ISSYS_MODIFIABLE IN ('IMMEDIATE', 'DEFERRED')

IMMEDIATE	Change takes effect immediately

# How to check which parameter files cannot be changed?

FALSE → Static, requires database restart



# PROCESS & SESSION:

 ## How to check total/active/inactive session?

SELECT STATUS, COUNT(*) FROM V$SESSION GROUP BY STATUS;

<img width="677" height="290" alt="image" src="https://github.com/user-attachments/assets/dd4c8eb9-1239-473a-8b47-bc3ec67fcf45" />

## How to identify and kill inactive session?

An INACTIVE session means the user is connected to the database but is not currently executing a SQL call.It does not necessarily mean the session is useless.

SELECT SID, SERIAL#, USERNAME, STATUS, LAST_CALL_ET, MACHINE, PROGRAM FROM V$SESSION WHERE STATUS = 'INACTIVE' AND USERNAME IS NOT NULL ORDER BY LAST_CALL_ET DESC;

<img width="637" height="390" alt="image" src="https://github.com/user-attachments/assets/af0cf6bc-1051-41f7-9b3c-4813b9c54b5f" />

## How to kill multiple inactive session via script?


## Commands to check blocking session

SELECT SID,SERIAL#,USERNAME,BLOCKING_SESSION,STATUS, EVENT, WAIT_CLASS FROM V$SESSION WHERE BLOCKING_SESSION IS NOT NULL;

<img width="677" height="360" alt="image" src="https://github.com/user-attachments/assets/830978de-638b-46c1-90d1-439329d724aa" />

## How to increase process parameters?

ALTER SYSTEM SET PROCESSES = 300 SCOPE = SPFILE;

<img width="592" height="346" alt="image" src="https://github.com/user-attachments/assets/80a54e42-2797-4feb-a765-4df326d2ae30" />

# ARCHIVELOG:

## How to set recovery file destination to '/u01/app/oracle/FRA'

1-mkdir -p /u01/app/oracle/FRA

ALTER SYSTEM SET DB_RECOVERY_FILE_DEST='/u01/app/oracle/FRA' SCOPE=BOTH;


ALTER SYSTEM SET DB_RECOVERY_FILE_DEST_SIZE=10G SCOPE=BOTH;


SHOW PARAMETER db_recovery_file_dest;






<img width="655" height="202" alt="image" src="https://github.com/user-attachments/assets/25fe2114-9b94-4d66-83fd-56c0efc8d86c" />

## How to set recovery file destination Size to 8900MB.

**ALTER SYSTEM SET DB_RECOVERY_FILE_DEST_SIZE = 8900M SCOPE=BOTH;**


<img width="632" height="252" alt="image" src="https://github.com/user-attachments/assets/5077ddce-24c9-4d6b-a3a5-797b73d66b25" />


## How to enable archivelog?

1-STARTUP MOUNT;

2-ALTER DATABASE ARCHIVELOG;

3-ALTER DATABASE OPEN;

4-SELECT LOG_MODE FROM V$DATABASE;

<img width="492" height="130" alt="image" src="https://github.com/user-attachments/assets/579b93f3-91f5-4bda-9436-d67866d438ea" />

## How to disable archivelog?
    

 1- STARTUP MOUNT;

2-ALTER DATABASE NOARCHIVELOG;

3-ALTER DATABASE OPEN;

4-SELECT LOG_MODE FROM V$DATABASE;


<img width="342" height="512" alt="image" src="https://github.com/user-attachments/assets/70fe181b-eacc-4230-b3bf-d4c6148d25d9" />


## How to Check size of archive generation per day 

******SELECT******
    ******TRUNC(COMPLETION_TIME) AS ARCHIVE_DATE,******
    ******ROUND(SUM(BLOCKS * BLOCK_SIZE) / 1024 / 1024, 2) AS ARCHIVE_MB******
******FROM V$ARCHIVED_LOG******
******WHERE COMPLETION_TIME >= TRUNC(SYSDATE)******
******GROUP BY TRUNC(COMPLETION_TIME);******

<img width="1527" height="82" alt="image" src="https://github.com/user-attachments/assets/ecb12519-9894-41be-8be2-6aa96ba714cb" />

## How to check FRA Usage

# DB CREATE/DROP & MULTIPLEXING:

## Manual Database Creation










      
      




