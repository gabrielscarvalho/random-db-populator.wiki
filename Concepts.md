Every table's column has 3 required info:

- `name`: the unique name of the column.
- `value generator`: a way to generate random values every time it is called
- `parser`: how should this generated value be treated in order to transform it into a valid query?

When we do this:
```typescript
   db.addTable('users')
      .addColumn('name', 'string', Random.FirstName())
      .addColumn('surname', 'string', Random.LastName());
   db.insert('users', { surname: 'Doe' })
```

This is the flow that is happening:

> - give me a name
> - `value-generator`: Robert
> - Ok, whoever knows how to deal with `string`, please format it to a valid query format.
> - `string parser`: "Robert"
> - Now create the query, but with surname: `Doe`
> - `PostgresDatabase`: `INSERT INTO users (name, surname) VALUES ("Robert", "Doe");`
