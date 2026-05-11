# TABLESPACES
 A tablespace is a logical storage unit in a database. The tablespace itself is logical, meaning users do not directly see physical disk storage.


                 TABLE
                  ↓
         TABLESPACE (Logical)
                  ↓
         DATAFILE (Physical)
                  ↓
                 DISK
 It stores:
  . tables

  . indexes
## view

  dba_tablespaces
## common use
  SYSTEM – core database metadata

  SYSAUX – auxiliary system data

  USERS – user data

  TEMP – temporary operations (sorting, joins)

  UNDO – rollback/transaction data

# datafile
 A datafile is a physical file stored on the operating system disk. It actually contains the real database data

## view
 
 dba_data_files;

 :users01.dbf
