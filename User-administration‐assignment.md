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


 

 
  
