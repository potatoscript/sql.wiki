# Database

* [List Database](#List-Database)
* [Create Database and User](#Create-Database)

# List-Database
```dos
   c:\PostgreSQL\bin>psql -h localhost -p 5432 -U postgres
   postgres = # \l show database
   postgres = # \d show tables
   postgres = # \q quit
```
#### [home](#Database)

# Create-Database
- login into superuser
```dos
   c:\PostgreSQL\bin>psql -U postgres
```
- create user
```dos
   postgres = # CREATE USER lim WITH
   postgres = # LOGIN
   postgres = # SUPERUSER
   postgres = # CREATEDB
   postgres = # CREATEROLE
   postgres = # INHERIT
   postgres = # PASSWORD 'lim';
   CREATE ROLE
   postgres = # \du
```
- create database
```dos
   c:\PostgreSQL\bin> createdb -h localhost -p 5432 -U lim mydatabase
```
- grant the privileges of db to user
```dos
   postgres = # GRANT ALL PRIVILEGES ON DATABASE mydatabase to lim;
   GRANT
   postgres = # \q
```
- access to database
```dos
   c:\PostgreSQL\bin>psql -U lim
```
- create table
```dos
   lim =# CREATE TABLE myTable(
   lim(# ID INT PRIMARY KEY NOT NULL,
   lim(# NAME           TEXT NOT NULL,
   lim(# AGE            INT NOT NULL,
   lim(# ADDRESS        CHAR(50),
   lim(# SALARY         REAL
   lim(# );
```
- list table
```dos
   lim =# \d
```
- delete table 
```dos,
   lim =# DROP TABLE myTable;
```
- Insert data
```dos
   lim =# INSERT INTO myTable(ID,NAME,AGE)VALUES('1','lim','18');
```
- Restore data from Backup database
  1. DROP SCHEMA and CREATE SCHEMA and GRANT SCHEMA to USER
```dos
     lim =# DROP SCHEMA public CASCADE
     lim =# CREATE SCHEMA public
     lim =# GRANT ALL ON SCHEMA public TO lim
```
  2. Restore the backup data to database
```dos
     psql -h localhost -p 5432 -U lim -d myDatabase -f data.sql 
```
- Backup Database
```dos
   pg_dump -h localhost -p 5432 -U lim myDatabase> data.sql
```
#### [home](#Database)



