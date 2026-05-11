#Common views

  Desc v$instance;

<img width="1295" height="766" alt="image" src="https://github.com/user-attachments/assets/4ebfaf22-4413-4c06-a995-b33c8684fdaa" />


<img width="852" height="610" alt="image" src="https://github.com/user-attachments/assets/7741b36e-5286-47ec-a0f7-56239a2f9b8e" />

## syntax check

 
<img width="1072" height="212" alt="image" src="https://github.com/user-attachments/assets/fe63b717-de5f-4f32-b6e0-cb4d0cac3b2e" />


## status datafile


desc dba_data_file;


select file_id,file_name,status from dba_data_files;


<img width="1030" height="396" alt="image" src="https://github.com/user-attachments/assets/d588ca2f-8960-431f-9c5d-74acdc0725f8" />


 
<img width="1061" height="372" alt="image" src="https://github.com/user-attachments/assets/4ef312f6-7a4a-4b97-9fd3-c482753247ae" />


## view tablespace


desc dba_tablespaces;


select tablespaces_name,status from dba_tablespaces;

 
<img width="990" height="437" alt="image" src="https://github.com/user-attachments/assets/0607161a-c894-497f-b294-3a4716f9caaa" />


<img width="940" height="600" alt="image" src="https://github.com/user-attachments/assets/a857acd7-2d0f-4a73-b994-12a16bb63a5c" />

select name from v$controlfile;

<img width="1142" height="441" alt="image" src="https://github.com/user-attachments/assets/54c20bd6-f097-48c4-9495-008b97fac95d" />

## nomount
 
v$instance(no work)

show parameter control_files;

<img width="1142" height="441" alt="image" src="https://github.com/user-attachments/assets/01252ce3-eebd-4e3e-8c25-b2ce09a20722" />

## log file

 select * from v$logfile;

  select * from v$log;

<img width="1902" height="712" alt="image" src="https://github.com/user-attachments/assets/b333c807-c16c-4d73-ba22-78e216b50b2d" />

<img width="700" height="517" alt="image" src="https://github.com/user-attachments/assets/ffaff741-3792-4e7d-b833-bae5124961b6" />
## Archivelog

 alter system switch logfile;
select * from v$log;


<img width="1917" height="377" alt="image" src="https://github.com/user-attachments/assets/04a88ca1-944a-4cc7-b540-beb2ee493829" />

<img width="787" height="691" alt="image" src="https://github.com/user-attachments/assets/aa47ca07-5175-48f2-90d8-2ccce0f75fff" />










