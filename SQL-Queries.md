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