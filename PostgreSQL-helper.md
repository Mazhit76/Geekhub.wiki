## Installation
Try to install postgreSQL with this guide with setting timezone 'Europe/Moscow'.
## If you catch a port error like '...TCP/IP on port 5432?' try to restart postgres:
```
rm /usr/local/var/postgres/postmaster.pid
pg_ctl -D /usr/local/var/postgres start
```
## Database was created with the folowing settings:
```
CREATE DATABASE financialagregator
WITH 
OWNER = geekworker
ENCODING = 'UTF8'
TABLESPACE = pg_default
LC_COLLATE = 'ru_RU.utf-8'
LC_CTYPE = 'ru_RU.utf-8'
CONNECTION LIMIT = -1
template=template0;
```
