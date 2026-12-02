**Prerequisite  for 12C**

**Step by step**

# yum install oracle-database-server-12cR2-preinstall -y

<img width="1406" height="847" alt="image" src="https://github.com/user-attachments/assets/0936fb78-95ac-4177-a3a9-464a4c5dfd86" />

**Change passwd**

passwd oracle

<img width="1425" height="402" alt="image" src="https://github.com/user-attachments/assets/4f39f82b-dc31-419e-b0e3-88988cd6be17" />

**unzip 12c **

<img width="1401" height="580" alt="image" src="https://github.com/user-attachments/assets/184f7ba3-7297-4f7a-8f16-e7b1545afb6f" />

after unzip 

<img width="922" height="255" alt="image" src="https://github.com/user-attachments/assets/f3f8e6db-f96b-4ac9-8d62-e102cb5d1eaf" />

login oracle user then go to oracle_ home after that run ./runinstaller

<img width="1000" height="472" alt="image" src="https://github.com/user-attachments/assets/eb465e95-4838-4bad-8ace-762ac5b2f756" />

<img width="845" height="647" alt="image" src="https://github.com/user-attachments/assets/7522ed04-b58c-4007-873e-72a3cc672032" />

<img width="936" height="667" alt="image" src="https://github.com/user-attachments/assets/dffbfafe-147c-4090-9345-1e290e91c716" />

<img width="876" height="637" alt="image" src="https://github.com/user-attachments/assets/b4270ac6-ae9c-4ed4-9df9-d403b9854659" />

Upgradation


<img width="896" height="555" alt="Screenshot 2026-11-15 110531" src="https://github.com/user-attachments/assets/5d68eb8a-74cc-4512-90a6-9137bf2694b3" />



<img width="685" height="537" alt="Screenshot 2026-11-15 111148" src="https://github.com/user-attachments/assets/79d5df65-cc5d-4a9a-b1d1-d7d8a5a3af06" />



<img width="841" height="181" alt="Screenshot 2026-11-15 112246" src="https://github.com/user-attachments/assets/ddc5363d-be84-4a9f-9c1f-6fe655fca2b7" />


Make a directory for Upgradation logs /u02/upgrade_to_19c/ (This is where all the logs will go during upgradation

<img width="712" height="200" alt="Screenshot 2026-11-16 101207" src="https://github.com/user-attachments/assets/14d4e7f8-b665-42b6-ab85-9988f75bc0b9" />

To create the file go to new location created and run:

java -jar /u01/app/oracle/product/19/dbhome_1/rdbms/admin/autoupgrade.jar -create_sample_file config

<img width="657" height="155" alt="Screenshot 2026-11-16 103402" src="https://github.com/user-attachments/assets/b771fa2a-bfb8-4cec-ba68-e658b4d5e441" />

This a template file  have to add our actual details here.



<img width="867" height="753" alt="Screenshot 2026-11-16 104008" src="https://github.com/user-attachments/assets/7753bb69-0416-4003-a4d5-e6f7de1072cf" />


<img width="848" height="662" alt="Screenshot 2026-11-16 122513" src="https://github.com/user-attachments/assets/79b89307-54ba-4660-8421-97ae67c01f53" />

See all these details in these directory

<img width="583" height="120" alt="Screenshot 2026-11-16 121901" src="https://github.com/user-attachments/assets/0bde3c94-cbfc-4ec6-9466-d9446931ae71" />

<img width="588" height="156" alt="Screenshot 2026-11-16 121950" src="https://github.com/user-attachments/assets/5e61a76e-0b16-45f3-a2c1-0728eac49ac6" />

run analysed

<img width="1902" height="415" alt="Screenshot 2026-12-02 115043" src="https://github.com/user-attachments/assets/d4c4ec44-01b8-4e52-a1ae-16aecc5df5ac" />

<img width="1347" height="718" alt="Screenshot 2026-12-02 115745" src="https://github.com/user-attachments/assets/8eaf31df-c66f-4e6b-8de7-374f9e826030" />

run deploy

<img width="1757" height="502" alt="Screenshot 2026-12-02 115722" src="https://github.com/user-attachments/assets/914334cf-eb8b-4608-a03c-3329b7963d8a" />

<img width="1307" height="521" alt="image" src="https://github.com/user-attachments/assets/5f3750c3-9187-41f0-b1ee-a8d12dd3b287" />

**move password file and spfile to new ORACLE_HOME/dbs location and listener and tns files to new ORACLE_HOME/network/admin location.**




<img width="1916" height="637" alt="image" src="https://github.com/user-attachments/assets/52d70614-7c28-4f33-b0a2-ff0f69b91eeb" />


**Let us set new ORACLE_HOME and new PATH for 19c**

<img width="1142" height="486" alt="image" src="https://github.com/user-attachments/assets/dc0bbb8f-f468-4b40-9615-4f309d126f00" />


**Let us do the post upgrade invalid object compilation and gather dictionary stats:**

<img width="1287" height="707" alt="image" src="https://github.com/user-attachments/assets/25124e81-7684-417a-b72a-e03ed3dd039f" />


**In our case the current timezone and latest timezone is same so we need not to do anything. If it is found different then the current timezone need to be updated.**

<img width="1112" height="647" alt="image" src="https://github.com/user-attachments/assets/2a9d9ba7-c3d8-4cc7-bbf0-2ff90389e139" />


<img width="1227" height="715" alt="image" src="https://github.com/user-attachments/assets/87033dd6-0088-48ae-ba6a-0c4b07bd5879" />





<img width="1066" height="325" alt="image" src="https://github.com/user-attachments/assets/f4cb7518-4302-4024-bccb-44a49775882b" />

<img width="775" height="156" alt="image" src="https://github.com/user-attachments/assets/c83ddd43-549f-457a-bbb8-6a57539f1876" />











