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

GRANT ALL PRIVILEGES ON DATABASE stock_db TO stock_user;
```
### Connection strings
```bash
DATABASE_URL=postgresql://user_name:StockStrongPassword@localhost:5432/DB_NAME
```