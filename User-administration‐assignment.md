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
  
  SELECT username,default_tablespace FROM dba_users WHERE username = 'SHAUSR';

<img width="947" height="120" alt="image" src="https://github.com/user-attachments/assets/b65a0a73-8a93-4a12-9bd1-3d15b0b3ec49" />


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


#  privilege

## 1.grant system prives (create session,create tablespace) to user SHAUSR ?

 grante create session,create tablespaces to SHAUSR;


<img width="815" height="212" alt="image" src="https://github.com/user-attachments/assets/88657cd9-b698-4fce-8444-3baba89e6947" />

## 2.grant system prives (create session,create tablespace) to user SHAUSR1 with admin option> 

 grant create session,create tablespace to SHAUSR1 with admin option;
 
<img width="741" height="172" alt="image" src="https://github.com/user-attachments/assets/8233da00-a56b-443e-aa4c-743ca05dd2ec" />

## how to check which user has admin privs ?

 select grantee,privilege ,admin_option from dba_sys_privs where grantee='SHAUSR1';

<img width="932" height="147" alt="image" src="https://github.com/user-attachments/assets/31b7fc04-b5a2-4bb6-b517-978e4504e9ce" />

##  11.grant object privs (select,insert) to user SHAUSR to access and insert hr.employee tables

 grant select,insert on hr.employee to SHAUSR;

<img width="667" height="597" alt="image" src="https://github.com/user-attachments/assets/98f6078f-b059-4965-a5e4-2a828c5914a8" />

<img width="1031" height="412" alt="image" src="https://github.com/user-attachments/assets/7850c03a-8e57-436f-9825-795db6ed9713" />

## Grant object privs(select,update) to user SHAUSR1 to access and append hr.employee table with grant option ?

grant select,update on hr.employee to SHAUSR1 with grant option;

 
<img width="1182" height="207" alt="image" src="https://github.com/user-attachments/assets/cf6dd552-6505-4c69-8993-716c56b5e156" />

## create a read user "SHA_READ" and grant select privs to access all hr schemas database object with script


 create user SHA_READ identified by oracle default tablespace hr quota 1g on hr;

<img width="985" height="451" alt="image" src="https://github.com/user-attachments/assets/668d56e0-8505-47b6-951a-755f43343fe3" />

## revoke system privs (create session,create tablespace) from user SHAUSR

   REVOKE CREATE SESSION, CREATE TABLESPACE FROM SHAUSR;

<img width="767" height="185" alt="image" src="https://github.com/user-attachments/assets/5bbec860-a1a8-44d2-9a69-a7bf13e28ebc" />

## 











 

 
  
