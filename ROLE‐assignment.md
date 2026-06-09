# # #  create a role name as SHAR1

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


# PROFILE

## how to check what is the default profile associated with database ?

 > desc dba_profiles;

<img width="1505" height="682" alt="image" src="https://github.com/user-attachments/assets/62065e11-3a54-4818-875f-1722ad5bf838" />

 
## how to create profile SHA_PR ?

> create profile SHA_PR limit
  SESSIONS_PER_USER 3
    FAILED_LOGIN_ATTEMPTS 5
    PASSWORD_LIFE_TIME 3;

<img width="830" height="645" alt="image" src="https://github.com/user-attachments/assets/52bf3629-66f3-4358-8f28-b1eb5c369d80" />

## how to create a profile with password limits password grace time 10 ?

 >create profile SHA_PR limit
   password_grace_time 10;
'
<img width="531" height="207" alt="image" src="https://github.com/user-attachments/assets/212361ce-897e-4627-ac9d-9e582b7925d0" />

## create a profile with resource limits : session per user unlimited ?

 > CREATE PROFILE SHA1 LIMIT
    SESSIONS_PER_USER UNLIMITED;

<img width="892" height="251" alt="image" src="https://github.com/user-attachments/assets/504fc3a6-3594-4a12-af58-7e43cf895d7f" />

<img width="917" height="387" alt="image" src="https://github.com/user-attachments/assets/622e23d4-96b1-4c2d-bf02-fd31522ec537" />



## how to assign a profile SHA_pr to user SHAUSR ?

> ALTER USER SHAUSR PROFILE SHA_PR;

<img width="987" height="185" alt="image" src="https://github.com/user-attachments/assets/d77dd996-e376-4d19-b161-71a9708a89ad" />


