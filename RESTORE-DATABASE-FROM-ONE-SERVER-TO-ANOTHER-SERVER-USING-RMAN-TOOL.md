# RESTORE DATABASE STEP BY STEP


Install Oracle Database software on the target server.

Create an RMAN backup of the source database, including the control file and archived redo logs.

Transfer the backup files to the target server using a secure file transfer method.

Start the target database instance in the NOMOUNT state.

Restore the control file using RMAN.

Mount the database.

Restore the database datafiles from the transferred backup.

Recover the database by applying the archived redo logs.

Open the database using resetlog.

<img width="1332" height="795" alt="image" src="https://github.com/user-attachments/assets/cc098d35-a894-4939-a448-04bddb46ec72" />


<img width="902" height="700" alt="image" src="https://github.com/user-attachments/assets/3bb8ddaf-c299-488f-b917-8373ee1ba379" />

<img width="1231" height="758" alt="image" src="https://github.com/user-attachments/assets/a6d39aab-2420-4a09-bb98-0a767dce3138" />

<img width="1288" height="786" alt="image" src="https://github.com/user-attachments/assets/f5a9cb1e-8637-4524-9983-c2367280b656" />

<img width="1277" height="720" alt="image" src="https://github.com/user-attachments/assets/1b713b1e-52d6-419b-86d8-e67d552e083d" />
