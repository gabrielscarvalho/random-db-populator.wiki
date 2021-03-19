After creating a query, it is possible to create its rollback.

```typescript

database.insert('t_user');
database.toSQL();

database.rollback();
```

Rollbacks are based on `setUniqueKeys` that will tell what are the unique keys to create the delete command.

```typescript
const tUser = database.addTable('user')
  .addColumn('id', 'int', autoIncrement.valueGen('user.id'))
  .addColumn('email', 'string', Random.Email({domain: 'google.com'}))
  .setUniqueKeys('id', 'email');
```
In this example, rollback will give you:
``` SQL
DELETE FROM user where "id"=1 AND "email"='tjsoafu@google.com';
```

