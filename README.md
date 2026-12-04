### Start container
```bash
docker compose up -d
```
### Enter docker postgres bash
```bash
docker exec -it postgres_shared psql -U postgres
```
### Create Database
```bash
CREATE DATABASE DB_NAME;
```
### Verify
```bash
\l
```
### Exit
```bash
\q
```
### Create separate users
```bash
CREATE USER user_name WITH PASSWORD 'StockStrongPassword';

GRANT ALL PRIVILEGES ON DATABASE DB_NAME TO user_name;
```
### Connection strings
```bash
DATABASE_URL=postgresql://user_name:StockStrongPassword@localhost:5432/DB_NAME
```
### Copy to container
```bash
docker cp db_dump/DB_NAME postgres_shared:/tmp/DB_NAME
```
### If error occurs while restoring, try to drop the database and create it again
```bash
$content = Get-Content db_dump\DB_NAME -Raw
[System.IO.File]::WriteAllText(
>>     ".\db_dump\UPDATED_DB_NAME",                                                                                                                                          
>>     $content,                                                                                                                                                                    
>>     [System.Text.UTF8Encoding]::new($false)                                                                                                                                      
>> )
```
### Copy to container if .sql
```bash
docker exec -it postgres_shared psql -U postgres -d DB_NAME -f /tmp/DB_NAME.sql 
```
### Copy to container if not .sql
```bash
docker exec -it postgres_shared pg_restore -U postgres -d DB_NAME -f /tmp/DB_NAME.sql 
```
### Server
```bash
docker exec -it postgres_shared \
  psql -U postgres -d finance_agent -c "\dt"

docker cp ~/finance_agent.dump postgres_shared:/tmp/finance_agent.dump
docker exec -it postgres_shared \
  pg_restore \
  -U postgres \
  -d finance_agent \
  --verbose \
  --exit-on-error \
  /tmp/finance_agent.dump
docker exec -it postgres_shared \
  psql -U postgres -d finance_agent -c "\dt"
docker exec -it postgres_shared \
  psql -U postgres -c \
  "SELECT datname, pg_size_pretty(pg_database_size(datname)) AS size FROM pg_database WHERE datname = 'finance_agent';"
docker exec -it postgres_shared \
  psql -U postgres -d finance_agent -c \
  "SELECT schemaname, relname, n_live_tup FROM pg_stat_user_tables ORDER BY relname;"
```

