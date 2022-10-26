# Notes

Just a place to keep some notes.

## Schema Notes

https://gist.github.com/bcomnes/608a93e3d90f6f57151765e1d3f1e876
https://gist.github.com/bcomnes/36cfdaf191b4733f2ed3bd90394c28bb

## Auth stuff

https://medium.com/@alexishevia/storing-passwords-securely-with-postgresql-and-pgcrypto-87151a318998


```sql
CREATE EXTENSION pgcrypto;

CREATE TABLE users (
    id SERIAL PRIMARY KEY,
   email TEXT NOT NULL UNIQUE,
   password TEXT NOT NULL
);
```

```sql
INSERT INTO users (email, password) VALUES (
  'johndoe@mail.com', 
  crypt('johnspassword', gen_salt('bf')) 
);
```

```sql
SELECT id 
  FROM users
 WHERE email = 'johndoe@mail.com' 
   AND password = crypt('johnspassword', password);
id
----
  1
(1 row)
SELECT id 
  FROM users
 WHERE email = 'johndoe@mail.com' 
   AND password = crypt('wrongpassword', password);
id
----
(0 rows)
```

## SQL & Migrations

- https://www.meetspaceapp.com/2016/04/12/passwords-postgresql-pgcrypto.html
- https://www.postgresql.org/docs/current/citext.html
- https://www.depesz.com/2010/03/02/charx-vs-varcharx-vs-varchar-vs-text/
- https://stackoverflow.com/questions/4848964/difference-between-text-and-varchar-character-varying
- https://dba.stackexchange.com/questions/68266/what-is-the-best-way-to-store-an-email-address-in-postgresql
- https://wiki.postgresql.org/wiki/Don%27t_Do_This#Don.27t_use_serial 
- https://github.com/panva/node-openid-client 
- https://www.starkandwayne.com/blog/uuid-primary-keys-in-postgresql/ 
- https://www.postgresql.org
- https://postgresapp.com
- https://eggerapps.at/postico/
- https://www.postgresqltutorial.com/postgresql-uuid/
- https://www.postgresql.org/docs/9.4/uuid-ossp.html
- https://medium.com/@alexishevia/storing-passwords-securely-with-postgresql-and-pgcrypto-87151a318998
- https://github.com/porsager/postgres
- [MySQL - How to insert into table that has many-to-many relationship - Stack Overflow](https://stackoverflow.com/questions/19714308/mysql-how-to-insert-into-table-that-has-many-to-many-relationship)
- [PostgreSql Many-to-Many with Non-relational SQL - Brendan Graetz](https://blog.bguiz.com/2017/postgres-many2many-sql-non-relational/)
- [query - Multi-row insert in many to many relationship in PostgreSQL - Database Administrators Stack Exchange](https://dba.stackexchange.com/questions/212888/multi-row-insert-in-many-to-many-relationship-in-postgresql)
- [Learn SQL](https://learnsql.com)

## SQL patch updates

> for example, if you want to insert or update column_to_update and return the whole row afterward you can do something like INSERT ... ON CONFLICT unique_key_column DO UPDATE column_to_update = EXCLUDED.column_to_update RETURNING *

- https://www.prisma.io/dataguide/postgresql/inserting-and-modifying-data/insert-on-conflict#using-the-do-update-action
- https://www.postgresql.org/docs/current/sql-insert.html#SQL-ON-CONFLICT

See also https://www.postgresql.org/docs/15/sql-merge.html in PostgreSQL 15

## Session notes

* https://github.com/jsumners/fastify-server-session
* https://github.com/fastify/fastify-flash
* https://github.com/mgcrea/fastify-session-redis-store
* https://github.com/mgcrea/fastify-session-sodium-crypto
* https://github.com/mgcrea/fastify-session
* https://github.com/Phara0h/fastify-good-sessions
* https://github.com/fastify/fastify-secure-session
* https://github.com/jsumners/fastify-server-session
* https://github.com/SerayaEryn/fastify-session
* https://github.com/fastify/middie
* https://github.com/fastify/fastify-express
* https://www.npmjs.com/package/express-session
* https://www.npmjs.com/package/connect-redis

## Full text search 

* https://blog.crunchydata.com/blog/postgres-full-text-search-a-search-engine-in-a-database

## Client side content extraction

https://www.youtube.com/watch?v=HiawfYnbX3Y

## e2e encryption

- https://jlongster.com/future-sql-web
- https://github.com/SocketDev/wormhole-crypto
- https://github.com/WebReflection/sqlite-worker

## CSS references

https://twitter.com/steve8708/status/1515413842657832964?s=12&t=UKrTFUOVUSTjQy8HOeiLlA

## URL Cleaning

- [DrKain/tidy-url: A Node Package & Userscript that removes tracking or garbage parameters from URLs making them shorter, cleaner and a lot nicer to read.](https://github.com/DrKain/tidy-url#readme)
- [inframanufaktur/clean-urls: Utility to remove tracking parameters from a URL](https://github.com/inframanufaktur/clean-urls)

## Email validation

- [I Knew How To Validate An Email Address Until I Read The RFC | You’ve Been Haacked](https://haacked.com/archive/2007/08/21/i-knew-how-to-validate-an-email-address-until-i.aspx/)
- [What's in a hostname?](https://www.netmeister.org/blog/hostnames.html)
- [Your E-Mail Validation Logic is Wrong](https://www.netmeister.org/blog/email.html)
- [check-if-email-exists](https://github.com/reacherhq/check-if-email-exists)
- [ergo example](https://github.com/ergochat/ergo/blob/stable/docs/MANUAL.md#email-verification) This app sends DKIM verified email without an external MTU. We should do that to if I can. 

## Twitter avatars

> I remember I had to fight it, I think it has to be max 400x400px, and upload it via the mobile web interface

## Markdown

- https://github.com/showdownjs/showdown
- https://github.com/micromark/micromark
- https://github.com/remarkjs/remark (lower level)

## Component style helpers

- https://github.com/WebReflection/ustyler#readme

## Heroku build pack stuff

- https://github.com/HYPERHYPER/heroku-buildpack-ffmpeg
- https://elements.heroku.com/search/buildpacks?q=yt-dlp
- https://github.com/getlantern/heroku-buildpack-yt-dlp
- https://github.com/Vincentvibe3/heroku-yt-dlp-buildpack/blob/main/bin/compile
- https://github.com/OzReinherz/heroku-yt-dlp-buildpack
- https://github.com/muhammedfurkan/heroku-buildpack-ytdlp