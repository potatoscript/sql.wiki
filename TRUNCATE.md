How to Reset auto increment counter in postgres 
```sql
   TRUNCATE TABLE myTable, myTable2 RESTART IDENTITY;
```
   This will also delete all the data in the table or tables