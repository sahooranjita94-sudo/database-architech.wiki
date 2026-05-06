# Oracle Database
  
  The Oracle relational database management system (RDBMS)provides an open, comprehensive, integrated approach to information management.
  A database is a collection of data treated as a unit. The purpose of a database is to store and retrieve related information.


   
<img width="1050" height="802" alt="image" src="https://github.com/user-attachments/assets/bb66ef51-46f3-4c20-bba6-b58515d27c62" />


# Instance: Database Configurations

The instance consists of memory structures and background processes associated with thatinstance. Every time an instance is started, a shared memory area called the System Global Area (SGA).
# Connecting to the Database Instance
  A connection is a communication pathway between a user process and an Oracle Database instance.

  • Connection: Communication between a user process and an instance
  • Session: Specific connection of a user to an instance through a user process

<img width="780" height="275" alt="image" src="https://github.com/user-attachments/assets/b3a355ab-a184-4029-a96e-54fdf52776df" />

# Oracle Database Memory Structures
Two basic memory structures are associated with an instance
  :System Global Area (SGA)-The SGA is shared by all server and background processes.
  :Program Global Areas (PGA)-A PGA is nonshared memory created by Oracle
Database when a server or background process is started.Memory regions that contain data and control information
for a server or background process

# Oracle Database Memory Structures
The SGA is the memory area that contains data and control information for the instance. There are various types

  ## Shared pool: Is a portion of the SGA
     – Library cache
     — Shared SQL area
     – Data dictionary cache
      – Control structures
    Caches various constructs that can be shared among users

  ## Database buffer cache: Is part of the SGA  
        Holds copies of data blocks that are read from data files 
        Is shared by all concurrent users 
        Caches blocks of data retrieved from the database

  ## Redo log buffer: Holds information about changes made to the database 
     Contains redo entries that have the information to redo changes made by operations such as DML and DDL

    Caches redo information (used for instance recovery) until it can be written to the physical redo log files stored on the disk
   

<img width="687" height="553" alt="image" src="https://github.com/user-attachments/assets/2f559137-667e-4b6f-8db0-d73f87ebc31a" />

## Background Processes
 ### Database writer process (DBWn)-Writes modified (dirty) buffers in the database buffer cache to disk, To advance the checkpoint .
### Log writer process (LGWR)-Writes the redo log buffer to a redo log file on disk
 -When a user process commits a transaction
– When the redo log buffer is one-third full
– Before a DBWn process writes modified buffers to disk
– Every 3 seconds
###  Checkpoint process (CKPT)-Control file
– Each data file header
• System monitor process (SMON)-Performs recovery at instance startup
• Cleans up unused temporary segments


### Process monitor process (PMON)-Performs process recovery when a user process fails
– Cleans up the database buffer cache
– Frees resources that are used by the user process
• Monitors sessions for idle session timeout
• Dynamically registers database services with listeners
###  Archiver processes (ARCn)-Copy redo log files to a designated storage device after a
log switch has occurred
• Can collect transaction redo data and transmit that data to
standby destinations

<img width="1023" height="668" alt="image" src="https://github.com/user-attachments/assets/0814571a-d86f-42f0-aab6-047b9bfb086a" />

# DATABASE/DATAFILES
An Oracle Database is a collection of physical files that store actual data and metadata on disk

<img width="511" height="395" alt="image" src="https://github.com/user-attachments/assets/91696eb7-585a-4993-ab7c-cf7ee12c192a" />
  

###    1. Data Files (.dbf)
 .Store actual data

 .Tables

 .Indexes

 .Organized into tablespaces

 .Example: users01.dbf

### 2. Control Files
 .Store database metadata

 .Database name

 .File locations

 .Checkpoint info

  .Required to start the database

### 3. Redo Log files
   .Store all changes

   .Used for crash recovery

  .Organized in log groups


###  How Database Works (Step-by-Step)


1.User sends SQL query(server process)

2.Query goes to Instance (SGA)(Library Cache-syntax check)

3.Oracle checks Shared Pool (SQL already exists or not)(Data Dictionary-semetic check)

4.Data searched in data Buffer Cache

5.If not found → read from Data Files(Hard Parse)

6.Any change → stored in Redo Log Buffer(after commite to add SCN(system change number)

7.LGWR writes redo to Redo Log Files(write every 3 sec)

8.DBWR writes data back to Data files(dirty buffers)(after checkpoint issue)







