##  create listener with port 1721 via netmgr ?

 *netmgr-create listener,add address,add database

<img width="1682" height="580" alt="image" src="https://github.com/user-attachments/assets/6d5e1f16-40d0-4e8c-90fa-222d618610df" />

## create tnsname file with manual method /

 first go to network then  select IPV4 ,then click manual option after that set IP address and netmask then click apply button.


<img width="1270" height="727" alt="image" src="https://github.com/user-attachments/assets/785be1ea-ea48-431e-bf5b-76163d4f40e3" />

## Perform db connectivity using service name

  when listener is down
  when listener is up

## how to stop , start the listener process ?

  LSNRCTL start LISTENER name

 LSNRCTL stop listener name

<img width="1092" height="802" alt="image" src="https://github.com/user-attachments/assets/39842a7b-1821-4b4e-87d7-f7d6573f7f7f" />



<img width="1140" height="696" alt="image" src="https://github.com/user-attachments/assets/8e1fa382-63b0-4f2d-89cc-c2153e0e1a24" />

## How to check status of listener?

 lsnrctl status 

  
<img width="797" height="225" alt="image" src="https://github.com/user-attachments/assets/bba66c98-9892-4f16-9b32-1afafff1e4c3" />

## what command you will use to reload listener ?

 lsnrctl reload

## how to check listener status from os prompt ?


lsnrctl status

<img width="797" height="225" alt="image" src="https://github.com/user-attachments/assets/bba66c98-9892-4f16-9b32-1afafff1e4c3" />

## how to kill listener process from os prompt?

ps -ef | grep tnslsnr
kill <PID>

## how to check listener log?

Listener Log File
/u01/app/oracle/diag/tnslsnr/hostname/listener/trace/listener.log









