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












