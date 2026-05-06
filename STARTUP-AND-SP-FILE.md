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

 .Memory size (SGA, PGA)
  .Database name
  .Control file locations

## Difference Between SPFILE and PFILE in Oracle Database

Feature                   SPFILE (Server Parameter File)                                     PFILE (Parameter File)                

                    

Filetype                        Binary(Dynamic)file                              text(static)file


Editable                          cannot edit manually                            edit manually

Managed By

Changes

Default Usage

Location

Security

