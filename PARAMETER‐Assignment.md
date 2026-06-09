## create profile from spfile to location '/home/oracle/init<sid.ora> 
## create password file with sys password as oracle1
## create parameter file in different loction /u01 and start the db to up and running condition
## how to check all parameter associated with database
## how to change spacificparameters with scope=both/spfile/memory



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

