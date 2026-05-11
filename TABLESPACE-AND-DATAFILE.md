# TABLESPACES
 A tablespace is a logical storage unit in a database. The tablespace itself is logical, meaning users do not directly see physical disk storage.


                 TABLE
                  ↓
         TABLESPACE (Logical)
                  ↓
         DATAFILE (Physical)
                  ↓
                 DISK


      
<img width="652" height="327" alt="image" src="https://github.com/user-attachments/assets/7d61a20e-0af4-4092-bb3c-a1612f68ecd0" />


 It stores:
  . tables

  . indexes
## view

  dba_tablespaces

<img width="957" height="797" alt="image" src="https://github.com/user-attachments/assets/e65ccbb2-6dec-4992-aa52-6875ef46f1ce" />


## common use
  SYSTEM – core database metadata

  SYSAUX – auxiliary system data

  USERS – user data

  TEMP – temporary operations (sorting, joins)

  UNDO – rollback/transaction data


   ## use of 

   Create tablespace

   Drop tablepaces

   tablespace offline

   tablespace onine

   tablespace backup

   tablespace restore

   tablespace resize



<img width="1272" height="576" alt="image" src="https://github.com/user-attachments/assets/741e01ec-3dc9-48a8-af9c-bffd366c0ced" />

<img width="797" height="406" alt="image" src="https://github.com/user-attachments/assets/a8112ce7-34ee-41c1-b154-c497e4bd30a8" />

<img width="1630" height="727" alt="image" src="https://github.com/user-attachments/assets/1f4f610a-fdd0-436c-a9d7-713d2c5f8dd6" />



       


# datafile
 A datafile is a physical file stored on the operating system disk. It actually contains the real database data

## Use of
  Add datafile

  Datafile offline

  Datafile online

  datafile resize

  Drop datafile

  datafile backup

 datafile restore

## view
 
 dba_data_files;

 users01.dbf

<img width="950" height="480" alt="image" src="https://github.com/user-attachments/assets/68416970-f5d4-42f0-8c4b-8e82bb122041" />
<img width="887" height="561" alt="image" src="https://github.com/user-attachments/assets/c102214d-b5e2-4f88-bbd3-563b2f81015a" />



 
