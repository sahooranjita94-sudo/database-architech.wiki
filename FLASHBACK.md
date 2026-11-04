# what is flashback

 >Flashback  is a feature that allows us to view or recover previous data after it has been changed or deleted.

>Flashback means going back to a previous point in time without performing a complete database recovery.

# Types of flashback

>Flashback Query – View old data using a timestamp or SCN.



>Flashback Version Query – View different versions of a row.



>Flashback Transaction Query – View changes made by a transaction.



>Flashback Table – Restore a table to a previous point in time.



>Flashback Drop – Recover a dropped table.



>Flashback Database – Rewind the entire database to a previous point in time.

>Flashback Data Archive – Store historical changes for long-term tracking.

**To check flashback and Enable **

> select name,flashback_on from v$database;

<img width="905" height="605" alt="image" src="https://github.com/user-attachments/assets/85e50dfd-ece4-45a2-81b7-30c3c3daaa65" />
