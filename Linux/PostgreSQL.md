# PostgreSQL

Day-to-day PostgreSQL 18 on Ubuntu: client install, `psql` meta-commands, users and databases, backup/restore, and opening the server to remote hosts. For the HA cluster see [HA-PostgreSQL](HA-PostgreSQL.md); for SQL syntax see [SQL/](../SQL/SELECT.md).

- [Install client](#install-client)
- [psql meta-commands](#psql-meta-commands)
- [Users & roles](#users--roles)
- [Databases](#databases)
- [Backup & restore](#backup--restore)
- [Passwordless postgres (peer auth)](#passwordless-postgres-peer-auth)
- [Remote access](#remote-access)
- [Handy queries](#handy-queries)

## Install client
```bash
sudo apt install postgresql-client-18
```

## psql meta-commands
```bash
sudo -i -u postgres    # switch to the postgres OS user
psql                   # open the prompt, then:
```
```sql
\du             -- list users/roles
\du+            -- roles with extra details
\l              -- list databases
\c <dbname>     -- connect to database
\conninfo       -- show current connection info
\dt             -- list tables
\dt+            -- list tables with size/details
\dn             -- list schemas
\db             -- list tablespaces
\d <table>      -- describe table
\d+ <table>     -- detailed table info
\di             -- list indexes
\dv             -- list views
\ds             -- list sequences
\df             -- list functions
\dT             -- list data types
\q              -- quit
```

## Users & roles
```bash
sudo -u postgres psql -c "\du"                                               # list roles
sudo -u postgres psql -c "SELECT rolname FROM pg_roles WHERE rolsuper = true;"  # list superusers

sudo -u postgres createuser <user>
sudo -u postgres createuser --interactive --pwprompt                         # prompts for name/password/rights
sudo -u postgres psql -c "CREATE USER <user> WITH PASSWORD '<pass>';"
sudo -u postgres psql -c "ALTER USER <user> WITH PASSWORD '<pass>';"

sudo -u postgres psql -c "ALTER ROLE <user> CREATEDB;"
sudo -u postgres psql -c "ALTER USER <user> WITH SUPERUSER;"
```

## Databases
```bash
sudo -u postgres psql -l                                         # list databases
sudo -u postgres psql -c "\l"
sudo -u postgres psql -c "SELECT datname FROM pg_database;"

sudo -u postgres createdb <dbname>
sudo -u postgres psql -c "CREATE DATABASE <dbname>;"
sudo -u postgres dropdb <dbname>
sudo -u postgres psql -c "DROP DATABASE <dbname>;"

sudo -u postgres psql -c "ALTER DATABASE <dbname> OWNER TO <user>;"
sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE <dbname> TO <user>;"

sudo -u postgres psql -d <dbname> -c "\dt"                       # list tables in a db
```

## Backup & restore
```bash
sudo -u postgres pg_dump -Fc <dbname> > backup.dump              # -Fc = custom format, needed by pg_restore
sudo -u postgres pg_restore -d <dbname> backup.dump

pg_restore -U postgres -d <dbname> /var/lib/postgresql/postgresql_<dbname>_backup.dump
cat postgresql_<dbname>_backup.dump | sudo -u postgres pg_restore --no-owner --no-privileges -d <dbname>

pg_restore --no-owner --no-privileges -d <dbname> <dump_file>.dump   # --no-owner: skip ALTER OWNER, --no-privileges: skip GRANTs
```
> Restoring a dump from another server? Use `--no-owner --no-privileges`, or the restore fails on roles that don't exist here.

## Passwordless postgres (peer auth)
1. Switch the `postgres` line in `pg_hba.conf` from `scram-sha-256` to `peer`:
```bash
sudo nano /etc/postgresql/18/main/pg_hba.conf
```
```
local   all             postgres                                peer
```
2. Restart, log in without a password, and drop the stored password:
```bash
sudo systemctl restart postgresql
sudo -u postgres psql
```
```sql
ALTER USER postgres WITH PASSWORD NULL;
\q
```

## Remote access
1. Allow the client subnet in `pg_hba.conf`:
```bash
sudo nano /etc/postgresql/18/main/pg_hba.conf
```
```
host    all             all             <client-subnet>/24          scram-sha-256
```
2. Listen on all interfaces:
```bash
sudo nano /etc/postgresql/18/main/postgresql.conf
```
```ini
listen_addresses = '*'
```
3. Restart and open the firewall:
```bash
sudo systemctl restart postgresql
sudo ufw allow from <client-subnet>/24 to any port 5432 proto tcp
```
4. Test:
```bash
sudo ss -nltp | grep 5432                          # on the server: should show 0.0.0.0:5432
nc -zv <server-ip> 5432                            # from the client
telnet <server-ip> 5432                            # or

psql -U <user> -h 127.0.0.1 -d postgres            # check the credentials locally first
psql -h <server-ip> -U <user> -d postgres          # then from the client (needs postgresql-client)
```
> Remote access needs **both** `pg_hba.conf` and `listen_addresses`. With only `pg_hba.conf`, the server still listens on localhost only and `nc` is refused.

## Handy queries
```bash
sudo -u postgres psql -At -c "SELECT current_database();"     # -A unaligned, -t tuples only (script-friendly)
sudo -u postgres psql -x -c "SELECT * FROM users LIMIT 1;"     # -x expanded (vertical) output
sudo -u postgres psql -c "SELECT * FROM pg_stat_activity;"     # live sessions
sudo -u postgres psql -c "SELECT version();"
sudo -u postgres psql -c "SELECT current_user, current_database();"
```
