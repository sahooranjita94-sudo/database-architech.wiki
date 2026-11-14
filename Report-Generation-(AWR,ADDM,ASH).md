# What is AWR,ADDM,ASH

In Oracle DBA, AWR, ADDM, and ASH are performance monitoring and troubleshooting tools. DBAs identify why a database is running slowly

1.** AWR – Automatic Workload Repository**

It helps us understand:

- Why the database is slow.

- Which SQL queries consume more resources.

- CPU and memory usage.

- Database wait events.

- I/O performance.

- Top SQL statements.

**AWR Report**:

<img width="815" height="777" alt="image" src="https://github.com/user-attachments/assets/db6faa1a-16ac-42b0-ae69-621ac1d8957a" />

<img width="667" height="567" alt="image" src="https://github.com/user-attachments/assets/ab65b851-8790-4048-af33-8351a15fad16" />

how to read AWR Report
<img width="1090" height="875" alt="image" src="https://github.com/user-attachments/assets/3d59d02e-d46b-4c1f-92da-ccdeb2599a32" />


<img width="865" height="327" alt="image" src="https://github.com/user-attachments/assets/1a3e0438-15e4-4fdb-9812-ea36e1d30ba5" />

# ADDM Report

**ADDM = Automatic Database Diagnostic Monitor**

ADDM report is used in Oracle Performance Tuning (PT) to identify database performance issues and provide recommendations.

1. How to generate ADDM report

**@$ORACLE_HOME/rdbms/admin/addmrpt.sql**

<img width="1051" height="716" alt="image" src="https://github.com/user-attachments/assets/c69514a1-ef64-4a67-9558-d6d25ced9854" />


<img width="860" height="237" alt="image" src="https://github.com/user-attachments/assets/564ed91a-626d-4a8c-83e3-d9f8deea1c13" />

<img width="966" height="812" alt="image" src="https://github.com/user-attachments/assets/0657ac45-5d9d-40ae-9414-762364f4578c" />

# ASH

ASH = Active Session History

ASH is an Oracle Performance Tuning (PT) tool used to monitor active database sessions and identify performance issues

It captures information about active sessions approximately every second

1. How to generate an ASH report


<img width="895" height="705" alt="image" src="https://github.com/user-attachments/assets/02e6c3af-cf42-41fd-9d94-cc67508df1ab" />







