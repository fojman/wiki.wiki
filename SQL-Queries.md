# Useful SQL queries

# Add `USER` to DB ([DATABASE]) as `db_owner` with role `db_owner`

```sql
USE [DATABASE]
go
create user [LOGIN] for login [LOGIN] with default_schema = dbo
go
ALTER ROLE [db_owner] ADD MEMBER [LOGIN]
go
```
* Dump/restore SQL srv dbs [SO](https://stackoverflow.com/questions/1126571/import-export-database-with-sql-server-server-management-studio)
* close all active coonections
```sql
For MS SQL Server 2012 and above

USE [master];

DECLARE @kill varchar(8000) = '';  
SELECT @kill = @kill + 'kill ' + CONVERT(varchar(5), session_id) + ';'  
FROM sys.dm_exec_sessions
WHERE database_id  = db_id('MyDB')

EXEC(@kill);
```
* restore DB from BAK file
```sql
use [master];

RESTORE DATABASE [eBate-Personal-Info-Prd-Savers]
FROM DISK = 'E:/1/sql_back/eBate-Personal-Info-Prd-Savers_9Sep.bak'
WITH REPLACE
---
```