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