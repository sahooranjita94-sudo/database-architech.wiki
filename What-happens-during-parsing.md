# Database status
 select name,open_mode from v$database;
 
<img width="537" height="115" alt="image" src="https://github.com/user-attachments/assets/0ec6ce4b-5bd4-4874-81bf-5765fcd09093" />

 # Parsing step by step

 1 nomount

 2 mount

 3 open

 
<img width="690" height="585" alt="image" src="https://github.com/user-attachments/assets/06bbb996-0d7e-493f-ba18-b8349d86dd86" />

 ## mount
  
<img width="681" height="312" alt="image" src="https://github.com/user-attachments/assets/f20c22aa-a826-4db7-afe7-31d835819358" />

 ## open mode:

 
<img width="502" height="191" alt="image" src="https://github.com/user-attachments/assets/24178af2-0901-47e8-a5f7-aa26f6a594c8" />

 # Syntax check
  
<img width="816" height="377" alt="image" src="https://github.com/user-attachments/assets/acd11821-5f84-49e3-a02a-144ee0244fb2" />

 # show datafiles

  desc dba_data_files;
 
 <img width="915" height="491" alt="image" src="https://github.com/user-attachments/assets/6eba7930-ae56-494a-8d84-24855b9a13dd" />

 # show tablespaces
 
 desc dba_tablespaces;
 
<img width="882" height="487" alt="image" src="https://github.com/user-attachments/assets/b4697093-d752-42bc-8576-5dd1919a9f99" />

 
<img width="792" height="780" alt="image" src="https://github.com/user-attachments/assets/28184723-fee9-42dd-b538-a10278c3e609" />

 # control file

 select name from v$controlfile;(don't show in nomount mode)

 
<img width="827" height="305" alt="image" src="https://github.com/user-attachments/assets/ca6fb846-0884-407b-b677-237161bbb966" />

 



 



 
 
