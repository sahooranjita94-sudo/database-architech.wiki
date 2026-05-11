# STARTUP in Oracle Database

 Startup is the process of starting Oracle instance and opening database in NOMOUNT, MOUNT, and OPEN stages.

STARTUP is the process of starting an Oracle database so users can access it.
It happens in 3 main stages.

<img width="336" height="196" alt="image" src="https://github.com/user-attachments/assets/0e6972d1-66a5-40a0-b4f1-3552659973e2" />

## 1. NOMOUNT Stage

  Only Instance starts

  SGA memory allocated

 Background processes start (DBWR, LGWR, SMON, PMON)

 Parameter file is read (init.ora / spfile)

Database files NOT opened


## 2. MOUNT Stage

 Database is linked to instance

 Control file is opened
 Oracle knows:
 Data file locations
 Redo log files

 Data files still NOT opened

## 3. OPEN Stage

 Database is fully available

 Data files opened
 Redo log files opened
 Users can access database

 Normal working stage

## SPFILE in Oracle Database

  SPFILE is a binary file that stores database initialization parameters used during startup.

 SPFILE (Server Parameter File) is a binary file AND Dynamic file that stores Oracle database initialization parameters.

 It is used when the database starts (STARTUP).

  sql>show parameter spfile

  spfileprod.ora

 .Memory size (SGA, PGA)
  .Database name
  .Control file locations



## Feature   sPFILE (server Parameter File)                                                                

                    

Filetype   -Binary(Dynamic)file                              


Editable    -cannot edit manually                            

Managed By-Oracle Server

Changes-Dynamic (no restart sometimes)


Location-Server-side

Security-More secure
## Parameter

db_name=prod

sga_size=

pga_size=

controlfile location

adum file location

FRA(fast recovery area)

db_block_size=

undo_tablespace=undotbs1


## PFILE (parameter file)

 pfile(Parameter File) is a text file(static),also called init.ora file that stores initialization parameters used when the database starts

 PFILE is a text-based initialization file that stores database parameters and is manually edited.

 Text file (readable)

 Manual editing possible

 Used during database startup

  Requires restart after changes

  Less secure than SPFILE

 Default name: init.ora

  >initprod.ora

sql>show parameter spfile(when value is null)

 Text file (human readable)

 Changes do not apply immediately

  Must restart database
PFILE is a manually editable text file (init.ora) that stores Oracle initialization parameters and is used during database startup

<img width="1067" height="887" alt="image" src="https://github.com/user-attachments/assets/a21a91d5-7772-4511-85bb-f1851c685ce4" />





