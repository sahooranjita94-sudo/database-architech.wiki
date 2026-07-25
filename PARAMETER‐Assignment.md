## create profile from spfile to location '/home/oracle/init<sid.ora> 

>CREATE SPFILE FROM PFILE='/home/oracle/initprod.ora';

<img width="745" height="110" alt="image" src="https://github.com/user-attachments/assets/0a5ac29b-18a6-4fc8-8f6a-0a479a00ef70" />

<img width="1117" height="606" alt="image" src="https://github.com/user-attachments/assets/f6f0cbdd-e104-4591-9f3d-b8d9fc44f643" />


## create password file with sys password as oracle1
## create parameter file in different loction /u01 and start the db to up and running condition

> CREATE PFILE='/u01/initprod.ora' FROM SPFILE;

<img width="622" height="171" alt="image" src="https://github.com/user-attachments/assets/ab792b5a-8e96-4427-81e7-0c778f94d065" />

## how to check all parameter associated with database

 > show parameter;

>show parameter db_name;

<img width="1067" height="712" alt="image" src="https://github.com/user-attachments/assets/9fdbfbaf-ed3b-4c5a-8384-f73e6b987aa5" />

## how to change spacific parameters with scope=both/spfile/memory

<img width="801" height="445" alt="image" src="https://github.com/user-attachments/assets/af4ac933-1d78-4627-a2de-021fa89d39f9" />


<img width="572" height="126" alt="image" src="https://github.com/user-attachments/assets/e8d026bc-44b7-4458-a4ab-075eb069ff35" />


>ALTER SYSTEM SET parameter_name = value SCOPE = BOTH;

>ALTER SYSTEM SET parameter_name = value SCOPE = SPFILE;

>ALTER SYSTEM SET parameter_name = value SCOPE = MEMORY;



## how to check which parameter required db bounce for the change to get reflected

  ISSYS_MODIFIABLE = 'FALSE' → Requires a database bounce (restart) for the change to be reflected.

  [SELECT name, value, issys_modifiable FROM v$parameter

  WHERE issys_modifiable = 'FALSE';]

## how to check which parameter file which can be change dynamically ?

 { SELECT name, value, issys_modifiable FROM v$parameter

 WHERE issys_modifiable IN ('IMMEDIATE', 'DEFERRED');}

 IMMEDIATE – The parameter can be changed immediately without restarting the database.
DEFERRED – The parameter can be changed dynamically, but the change takes effect only for new sessions.

 
<img width="692" height="542" alt="image" src="https://github.com/user-attachments/assets/e79af773-338d-42a3-ad79-7d02ef03b9f4" />


## how to check which parameter files cannot be changed?

 >desc v$parameter

select num,name,issys_modifiable from v$parameter;

IMMEDIATE – Can be changed immediately.
DEFERRED – Changes apply only to new sessions.
FALSE – Cannot be changed dynamically; requires a database restart

<img width="862" height="452" alt="image" src="https://github.com/user-attachments/assets/2b8ee36e-2a62-43ec-8c6f-4fa78900d0aa" />

<img width="712" height="576" alt="image" src="https://github.com/user-attachments/assets/57a4bdb8-a0ee-4b53-aff6-7599ebb38bbc" />

