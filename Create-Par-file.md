# parfile

A PARFILE is a parameter file used with Data Pump Export or Import to store EXPDP or IMPDP parameters in a file and pass them together to the job

It is a text file where you save the parameters for an EXPDP or IMPDP job


<img width="692" height="377" alt="image" src="https://github.com/user-attachments/assets/5a8b03b0-7c5f-4236-8b3a-beb65bd18933" />




 ## vi full_prod.par

{ directory=sha

dumpfile=full_prod.dmp

logfile=full_prod.log

job_name=full_expdp

full=y

}

chmod 775 full_prod.par

!expdp system/oracle parfile=/u02/expdp/full_prod.par (paste parfile location)

<img width="1100" height="493" alt="image" src="https://github.com/user-attachments/assets/29f78a55-e12e-4cd9-a21f-a5f368183e00" />








