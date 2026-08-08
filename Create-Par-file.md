# parfile

A PARFILE is a parameter file used with Data Pump Export or Import to store EXPDP or IMPDP parameters in a file and pass them together to the job

It is a text file where you save the parameters for an EXPDP or IMPDP job



 ## vi full_prod.par

{ directory=sha

dumpfile=full_prod.dmp

logfile=full_prod.log

job_name=full_expdp

full=y

}

chmod 775 full_prod.par

!expdp system/oracle parfile=/u02/expdp/full_prod.par (paste parfile location)







