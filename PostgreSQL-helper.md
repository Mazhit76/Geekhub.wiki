## Installation
Try to install postgreSQL with this guide with setting timezone 'Europe/Moscow'.
## If you catch a port error like '...TCP/IP on port 5432?' try to restart postgres:
```
rm /usr/local/var/postgres/postmaster.pid
pg_ctl -D /usr/local/var/postgres start
```