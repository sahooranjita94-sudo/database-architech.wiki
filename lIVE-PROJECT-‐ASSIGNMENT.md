# PARAMETER & PASSWORDFILE:

* Create pfile from spfile to location '/home/oracle/init<sid.ora>'

**create pfile='/home/oracle/initprod.ora' from spfile;**

<img width="832" height="337" alt="image" src="https://github.com/user-attachments/assets/b8b9e862-05a5-429a-a4b0-96b72063efa3" />



* Create password file with sys password as oracle1

* Create parameterfile in different location /u01 & start the DB to up and running condition.

 **create pfile='/u01/initprod.ora' FROM SPFILE;**  
shut immediate;
startup pfile='/u01/initprod.ora';

<img width="776" height="297" alt="image" src="https://github.com/user-attachments/assets/dbff2215-4d90-4f4e-92b9-cf7eeb30115b" />


* How to check all parameters associated with database?

** SELECT name, value, display_value, isdefault, issys_modifiable FROM v$parameter**

<img width="740" height="512" alt="image" src="https://github.com/user-attachments/assets/c1297ecc-5a6f-4288-8261-144df68caf1b" />



* How to change specific parameters with Scope=both/spfile/memory?

 **ALTER SYSTEM SET parameter_name = value SCOPE = BOTH;**

* How to check which parameter files required DB bounce for the changes to get reflected?

 **SELECT name, value, issys_modifiable FROM v$parameter**

FALSE-change requires restart

* How to check which parameter files which can be change dynamically ?
* How to check which parameter files cannot be changed?

# Startup & Shutdown Stages:

## How to start DB in restricted mode.


NORMAL	 - All users with valid privileges can connect

RESTRICTED  - Only users with RESTRICTED SESSION privilege can connect

DISABLE RESTRICTED SESSION - Removes restricted mode and allows normal connections


SQL> STARTUP RESTRICT;

SQL> SELECT LOGINS FROM V$INSTANCE;

<img width="652" height="522" alt="image" src="https://github.com/user-attachments/assets/80075389-5ce2-4901-a7b1-d3594dc3a9d0" />

##  How to bring DB to no restricted mode.

SQL> ALTER SYSTEM DISABLE RESTRICTED SESSION;


<img width="477" height="382" alt="image" src="https://github.com/user-attachments/assets/76061fa2-1ec5-4618-9e27-a094636baaa8" />

# Listener & TNSnames:

## Create listener with port 1721 via netmgr.

netmgr

create listener name and put port number


<img width="572" height="403" alt="Screenshot 2026-11-22 111808" src="https://github.com/user-attachments/assets/35511d6e-91b0-46e2-a39e-a8ea1060c1e6" />



<img width="577" height="555" alt="image" src="https://github.com/user-attachments/assets/24c7c2dd-5ce5-4347-bef6-d2f6885e6b9f" />

## Create TNSnames file with manual method.

cd $ORACLE_HOME/NETWORK/ADMIN

vi tnsnames.ora

<img width="642" height="287" alt="image" src="https://github.com/user-attachments/assets/b218ea61-15bc-42f5-9c2a-af1558b7aa81" />


<img width="632" height="407" alt="image" src="https://github.com/user-attachments/assets/fb63e4c2-f06b-43bf-abf3-3a462852c672" />

Perform DB connectivity using service name:

  -> When Listener is down.

Lsnrctl stop

<img width="900" height="217" alt="image" src="https://github.com/user-attachments/assets/c0a0b830-2076-4471-a205-f1611afeff91" />


  -> When Listener is up.


## List out some ORA error if user is not able to do connectivity  using service name due to listener issues?





ORA-12541 → Listener is down.



ORA-12514 → Service name is not registered.



ORA-12520 → Handler is not available.



ORA-12518 → Connection handoff failed.



ORA-12170 → Connection timeout.

## How to stop, start the Listener Process

**# lsnrctl stop**


<img width="891" height="185" alt="image" src="https://github.com/user-attachments/assets/e6dcd385-d102-464f-8672-00e13fb9ed69" />

## How to check status of listener?

**lsnrctl status**

<img width="957" height="447" alt="image" src="https://github.com/user-attachments/assets/aa582b01-5af2-445c-b42f-572844653956" />

## What command you will use to reload listener?

**lsnrctl reload**

<img width="831" height="162" alt="image" src="https://github.com/user-attachments/assets/08daff5c-8fcc-48b1-a0a4-e9d9d747cb38" />

## How to check listener status from OS prompt?

**ps -ef | grep tns**


<img width="1092" height="122" alt="image" src="https://github.com/user-attachments/assets/3ddf79c1-57af-4959-8164-9ea907e6eb13" />

## How to kill listener process(PID) from OS prompt?


**ps -ef | grep tnslsnr**

kill -9 9559


<img width="1085" height="122" alt="image" src="https://github.com/user-attachments/assets/7f849159-901e-42df-9498-198ce543312f" />

## How to check listener logs?


$ORACLE_BASE/diag/tnslsnr/<hostname>/listener/trace/

tail -50 listener.log

<img width="1612" height="551" alt="image" src="https://github.com/user-attachments/assets/beab41db-77de-483a-bd96-25fc8cdf3d47" />

# Tablespace and datafiles 

## Create a tablespace sha_tb01.


**CREATE TABLESPACE sha_tb01 DATAFILE '/u01/app/oracle/oradata/PROD/sha_tb01.dbf' SIZE 100M AUTOEXTEND ON;**



<img width="667" height="216" alt="image" src="https://github.com/user-attachments/assets/55ca9c13-dbe9-4527-9f0c-9289eea08e24" />

## Create a datafile named as shadb01.dbf in '/opt/stage/shadb01.dbf' with size 2GB

mkdir -p /opt/stage

ALTER DATABASE DATAFILE '/opt/stage/shadb01.dbf' RESIZE 3G;

<img width="527" height="60" alt="image" src="https://github.com/user-attachments/assets/ef2ded56-a283-470d-828c-5137a5a806b3" />



<img width="770" height="62" alt="image" src="https://github.com/user-attachments/assets/b4b3052e-1ab4-424b-ab2d-ca26fd460e89" />

<img width="741" height="442" alt="image" src="https://github.com/user-attachments/assets/7ec34055-2567-4caf-8ff9-4db32543a1f9" />

## How to resize datafile shadb01.dbf to 4GB

**ALTER DATABASE DATAFILE '/opt/stage/shadb01.dbf' RESIZE 4G;**


<img width="650" height="240" alt="image" src="https://github.com/user-attachments/assets/281655c0-9cb6-4868-829c-2cfa2eadd678" />

## How to check list of datafiles and tablespaces in database.



**SELECT tablespace_name, file_name FROM dba_data_files;**

<img width="772" height="457" alt="image" src="https://github.com/user-attachments/assets/9d53acc9-4d69-458b-9635-c423893c4380" />

## Command to check tablespace utilization (%free,%used)

<img width="1856" height="250" alt="image" src="https://github.com/user-attachments/assets/39ed6913-bae7-4c4f-b94f-4fe3d27038e7" />

## How will you check the number of datafile & its size which belongs to spcific tablespace.

## How to Drop non default datafile


**ALTER TABLESPACE sha_tb01 DROP DATAFILE '/opt/stage/shadb01.dbf';**
























