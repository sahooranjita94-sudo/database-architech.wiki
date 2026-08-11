# !expdp system/oracle attach=SYS_EXPORT_FULL_01 (jobs_name)

>export stop

>export start



<img width="948" height="717" alt="image" src="https://github.com/user-attachments/assets/7c26143d-1848-416b-8e7c-0595f735623a" />

<img width="956" height="682" alt="image" src="https://github.com/user-attachments/assets/8cd3919f-44eb-43b2-81ed-8ac4a3c6e496" />

<img width="918" height="712" alt="image" src="https://github.com/user-attachments/assets/338ea91b-ea12-4ee7-b27d-c57af662ceb5" />



# REMAP

If you mean REMAP in an Oracle logical backup/Data Pump import, it is used with impdp to import objects into a different schema, tablespace, or both.

REMAP SCHEMAS=OLD NAME : NEW NAME

**remap schemas=scott:ranjita**

!impdp system/oracle directory=sha dumpfile=scott.dmp remap_schema=scott:ranjita

<img width="945" height="573" alt="image" src="https://github.com/user-attachments/assets/7c01537a-82de-4add-8a17-9cc97893ffc8" />

<img width="997" height="617" alt="image" src="https://github.com/user-attachments/assets/71d5cfd8-6bce-4c2a-9d03-0dbfcaa6f176" />


