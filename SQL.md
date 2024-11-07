# SQL
## [CREATE DATABASE](https://www.postgresql.org/docs/current/sql-createdatabase.html)
```sql
CREATE DATABASE <dbname>;
```
## [CREATE TABLE](https://www.postgresql.org/docs/current/sql-createtable.html)
```sql
CREATE TABLE <table_name>(
    <column_name> <data_type> PRIMARY KEY,
    <column_name> <data_type>,
    ...
    <column_name> <data_type>
);
```
## [INSERT](https://www.postgresql.org/docs/current/sql-insert.html)
```sql
INSERT INTO <table_name>(<column_name>, <column_name>, ..., <column_name>)
VALUES (<value>, <value>, ..., <value>),
       (<value>, <value>, ..., <value>),
       ...,
       (<value>, <value>, ..., <value>);
```
## [SELECT](https://www.postgresql.org/docs/current/sql-select.html)
```sql
SELECT * FROM <table_name>;
```
## [JOIN](https://www.postgresql.org/docs/current/queries-table-expressions.html)
```sql
SELECT * 
FROM <table_name> 
     JOIN <table_name> 
     ON <PRIMARY KEY>=<FOREIGN KEY>;
```
## [UPDATE](https://www.postgresql.org/docs/current/sql-update.html)
```sql
UPDATE <table_name>
SET <column_name>=<value>, <column_name>=<value>, ..., <column_name>=<value>;
```
## [DELETE](https://www.postgresql.org/docs/16/sql-delete.html)
```sql
DELETE FROM <table_name>;
```