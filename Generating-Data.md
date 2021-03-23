You have 4 places that you can generate your data. They allow you to have more generic or more realistic data.
The places are:


## When creating table:
```typescript
database.addTable('t_user')
  .addColumn('name', 'string', Random.FirstName()); // Random.FirstName() is a fn that give the more generic data.
```

## After generating new row:
This method is useful for example in situations that fields **inside the same table** are affected by other fields.
Eg. `total_price` depends on `freight_price` and `discount_price`. You can create this function to every new register have a valid total_price.
```typescript
database.addTable('t_user')
  .afterGenerateData((dataRow: iDataRow) => {
    dataRow.setRawValue('name', 'John');
    return dataRow;
  })
```

## After inserting a new register.
Useful for specific scenarios.
```typescript
const dataRow = database.insert('t_user');
dataRow.setRawValue('name', 'John');
```

## When creating the insert
```typescript
database.insert('t_user', { name: 'John'});
```






