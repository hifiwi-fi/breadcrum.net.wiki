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
