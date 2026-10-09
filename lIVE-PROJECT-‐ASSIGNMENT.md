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