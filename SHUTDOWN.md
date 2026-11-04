# What is shutdown in oracle DBA and Types

In Oracle DBA SHUTDOWN is used to stop the Oracle database. There are 4 types of shutdown mode


<img width="1090" height="480" alt="image" src="https://github.com/user-attachments/assets/5b606d3f-3451-48e4-983c-03b65332e31e" />




1. **SHUTDOWN NORMAL**

> Waits for all users to disconnect.

> Does not allow new connections.

> Database closes properly.

>No recovery is required when restarting


<img width="990" height="472" alt="image" src="https://github.com/user-attachments/assets/07f74293-20d2-42bb-9587-4556b9d6afc0" />

<img width="707" height="335" alt="image" src="https://github.com/user-attachments/assets/740f13dd-44d6-4314-8116-4201736760f1" />

<img width="681" height="395" alt="image" src="https://github.com/user-attachments/assets/e77e932e-8a1f-4055-845e-d7a3c55cf104" />









2. **SHUTDOWN TRANSACTIONAL**

> Waits for active transactions to complete.

>Does not allow new transactions.

>Disconnects users after their transactions finish.

>No recovery is required.


<img width="1090" height="480" alt="image" src="https://github.com/user-attachments/assets/d99ba963-0ccd-4fee-a71b-007376d3e3ca" />


<img width="570" height="257" alt="image" src="https://github.com/user-attachments/assets/8d3f94fa-dc0b-426e-9ba8-6d60cd9fb176" />





3. **SHUTDOWN IMMEDIATE**

> Disconnects all users immediately.

>Rolls back uncommitted transactions.

>Closes the database properly.

>No recovery is required.


<img width="695" height="155" alt="image" src="https://github.com/user-attachments/assets/99272e9b-34a6-476e-94c0-d75c16eaf054" />


<img width="452" height="191" alt="image" src="https://github.com/user-attachments/assets/3c4a8fce-10a8-4bb9-aaba-4431951f92bc" />







4. **SHUTDOWN ABORT**

>Stops the database immediately.

>Does not wait for users.

>Does not roll back transactions at shutdown.

>Instance recovery is required when restarting.


<img width="342" height="137" alt="image" src="https://github.com/user-attachments/assets/dc87fbdb-ef42-47d5-8749-3da6f3b1ea2c" />



<img width="1047" height="482" alt="image" src="https://github.com/user-attachments/assets/8a190985-a494-4e23-a35d-f5c6c4fe0733" />







<img width="727" height="261" alt="image" src="https://github.com/user-attachments/assets/d17aac96-b433-4611-a636-5198731f57b4" />

<img width="692" height="412" alt="image" src="https://github.com/user-attachments/assets/ca8ab207-150f-4a24-8f7f-9803ea242a0a" />








