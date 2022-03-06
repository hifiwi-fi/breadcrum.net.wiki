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