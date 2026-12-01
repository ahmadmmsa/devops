# pgloader

Migrates a whole database (schema + data + indexes) from SQLite, MySQL or MS SQL into PostgreSQL in one command. Simple cases are a one-liner; anything with tuning or renames goes in a `.load` command file.

- [SQLite → PostgreSQL](#sqlite--postgresql)
- [MySQL → PostgreSQL](#mysql--postgresql)
- [MS SQL → PostgreSQL](#ms-sql--postgresql)
- [Gotchas](#gotchas)

## SQLite → PostgreSQL
One-liner:
```bash
pgloader /var/www/app/database.sqlite postgresql://postgres:<password>@localhost:5432/<target_db>
```
Command file, with memory tuning for big databases (> 10 GB):
```bash
nano migrate.load
```
```sql
LOAD DATABASE
     FROM sqlite:///var/www/app/database.sqlite
     INTO postgresql://postgres:<password>@localhost:5432/<target_db>

WITH include drop, create tables, create indexes, reset sequences, foreign keys

 SET PostgreSQL parameters
     work_mem to '64MB',
     maintenance_work_mem to '512MB';
```
```bash
pgloader migrate.load
```

## MySQL → PostgreSQL
```sql
LOAD DATABASE
     FROM mysql://<dbuser>:<dbpass>@localhost/<source_db>
     INTO postgresql://<pguser>:<pgpass>@localhost/<target_db>

 WITH include drop, create tables, create indexes, reset sequences,
      workers = 4, concurrency = 1

  SET PostgreSQL parameters
      maintenance_work_mem to '128MB',
      work_mem to '12MB'

 CAST type datetime to timestamptz drop default drop not null;
```

## MS SQL → PostgreSQL
MS SQL needs a command file (`mssql.load`) so the `dbo` schema can be mapped to `public`:
```sql
LOAD DATABASE
     FROM mssql://sa:<password>@localhost:1433/<source_db>
     INTO postgresql://<pguser>:<pgpass>@localhost/<target_db>

 WITH include drop, create tables, create indexes, reset sequences

 ALTER schema 'dbo' rename to 'public';
```
```bash
pgloader mssql.load
```

## Gotchas
> - **Create the target database first.** pgloader creates tables, schemas and indexes, but not the database itself.
> - **Always keep `reset sequences`.** It moves each sequence to the current max ID, so the app's next `INSERT` doesn't hit a primary-key collision.
> - **Slashes in SQLite paths:** absolute path = three slashes (`sqlite:///var/db/app.db`), relative path = two (`sqlite://relative/path.db`).
