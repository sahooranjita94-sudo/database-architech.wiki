#  create a role name as SHAR1

  > create role SHAR1

  
<img width="337" height="82" alt="image" src="https://github.com/user-attachments/assets/6289c128-a412-459b-894f-86169d16526c" />

## Grant create session,create tablespace privs to SHAR1
 
> Grant create session,create table to SHAR1;

 
<img width="552" height="147" alt="image" src="https://github.com/user-attachments/assets/b33c0d81-9d77-479f-8493-b89f51b819f4" />

## Grant role SHAR1 to user SHAUSR

  > grant SHAR1 to SHAUSR;

<img width="340" height="87" alt="image" src="https://github.com/user-attachments/assets/21674064-89cc-4a78-8d62-1042399d6b60" />


## Revoke SHAR1 to user SHAUSR

 > revoke SHAR1 from SHAUSR;

<img width="407" height="87" alt="image" src="https://github.com/user-attachments/assets/1bf7855d-3e32-4636-89dd-f84db9d3a0b1" />

## How to check what privs is present in specific roles ?

>  desc role_sys_privs

<img width="846" height="552" alt="image" src="https://github.com/user-attachments/assets/ed1f7e76-d35c-4a15-8c6d-237985135089" />

## How to how many roles are created at db level ?

 > SELECT COUNT(*) FROM dba_roles;

<img width="682" height="395" alt="image" src="https://github.com/user-attachments/assets/8da6a99b-9972-44b0-a8e8-204c6634c022" />

