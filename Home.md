# PostgreSQL helper
## Installation
If you catch a port error like '...TCP/IP on port 5432?' try to restart postgres:
Database was created with the folowing settings:
In mainapp migrations file you need to add following to set GinExtension (for GIN Index):
Install trigram:
## Search
 Add a custom sidebar
Clone this wiki locally
https://github.com/pythonagile449/GeekHub.wiki.git
## Installation
Try to install postgreSQL with this guide with setting timezone 'Europe/Moscow'.

If you catch a port error like '...TCP/IP on port 5432?' try to restart postgres:
rm /usr/local/var/postgres/postmaster.pid
pg_ctl -D /usr/local/var/postgres start
Database was created with the folowing settings:

'''

CREATE DATABASE geekhub
WITH 
OWNER = geekhub
ENCODING = 'UTF8'
TABLESPACE = pg_default
LC_COLLATE = 'ru_RU.utf-8'
LC_CTYPE = 'ru_RU.utf-8'
CONNECTION LIMIT = -1
template=template0;

'''

In mainapp migrations file you need to add following to set GinExtension (for GIN Index):
from django.contrib.postgres.operations import UnaccentExtension, TrigramExtension, BtreeGinExtension

class Migration(migrations.Migration):
    ...

    operations = [
        BtreeGinExtension(),
        TrigramExtension(),
        UnaccentExtension(),
        ...
    ]
Install trigram:
django documentation
Enter into your database psql geekhub and run command:
CREATE EXTENSION pg_trgm;

