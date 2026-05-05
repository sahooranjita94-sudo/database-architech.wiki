# Oracle Database
  
  The Oracle relational database management system (RDBMS)provides an open, comprehensive, integrated approach to information management.
  A database is a collection of data treated as a unit. The purpose of a database is to store and retrieve related information.


   
<img width="672" height="543" alt="image" src="https://github.com/user-attachments/assets/e828ae5d-39aa-488f-af26-ca8ffc5055a1" />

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







