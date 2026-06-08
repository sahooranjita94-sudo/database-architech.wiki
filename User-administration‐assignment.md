## 1.creater a user name as SHAUSR

 creater user SHAUSR identified by oracle;

 
<img width="661" height="177" alt="image" src="https://github.com/user-attachments/assets/5a9062ac-c4c3-4e69-b2e7-808de519879a" />

<img width="548" height="262" alt="image" src="https://github.com/user-attachments/assets/b3f0ef6b-914b-42c4-907d-e4c10781126b" />

## 2.How to check number of user and their account status at DB level ?

 select username ,account_status from dba_users order by username;

 select count(*) from dba_users;

<img width="712" height="667" alt="image" src="https://github.com/user-attachments/assets/3626e058-898b-4c22-bfd6-23832a7b4871" />

<img width="565" height="262" alt="image" src="https://github.com/user-attachments/assets/b6ec5778-8fcc-4197-a869-250dbc98de47" />

##  3.How to lock user account ?

 **alter user username account lock ;**
 
<img width="562" height="257" alt="image" src="https://github.com/user-attachments/assets/2ae0f9f7-c617-4abf-8756-9c451de2479c" />

##  4. How to unlock user account ?

 **alter user username account unlock ;**

<img width="637" height="367" alt="image" src="https://github.com/user-attachments/assets/88591065-285f-4b3a-b0db-d4f64d976991" />


<img width="580" height="262" alt="image" src="https://github.com/user-attachments/assets/cc1d059b-9b62-4085-84c3-892631c3b7de" />

## 5.How to identify the default tablespace allocated to particular user ?

##  6.How to drop a user noemally and with cascade option?

## 7.how to check system privilege assigned to a user?

  desc dba_sys_privs;

<img width="780" height="346" alt="image" src="https://github.com/user-attachments/assets/82a6f423-8fcf-4ea2-8dbf-03fa9431bb0b" />


 grant create session to username;
  
<img width="651" height="340" alt="image" src="https://github.com/user-attachments/assets/923d8de6-2aa2-443e-89b8-4c24075bfe3b" />

 
<img width="492" height="112" alt="image" src="https://github.com/user-attachments/assets/93daeb11-1370-41e0-a036-b35703a026bf" />

 
 
<img width="692" height="462" alt="image" src="https://github.com/user-attachments/assets/d9fa4dda-2eaa-4ff6-8ea2-23751a99ef99" />



## 8. How to check object privilege assigned to a user ?

  grant create table to username;

 alter user username quato 1g on users;

 
<img width="662" height="615" alt="image" src="https://github.com/user-attachments/assets/52324e51-acdc-471f-b516-efc9d35547d7" />

<img width="525" height="142" alt="image" src="https://github.com/user-attachments/assets/30d55512-7ca0-4f77-9769-8cf972c1dcae" />


## 9. How to check what roles is assigned to a user ?
## 10. Create a script to kill session of a specific user ?


 

 
  
