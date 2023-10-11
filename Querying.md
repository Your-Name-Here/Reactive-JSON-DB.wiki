Assuming that you initialized the database like in [Installation](https://github.com/Your-Name-Here/Reactive-JSON-DB/wiki/Installation)

# Fetch Query

```javascript
import { Operators } from 'reactive-db';

const JOHN = new Query('users')

JOHN.where({
  column: 'name',
  op: Operators.EQ,
  value: 'John'
}).limit(1);
```
# Delete
You can create a new query or reuse the JOHN query
```javascript
users.delete(JOHN)
```
# Insert
```javascript
const USERS = database.tables.get('users')

if ( !USERS ) throw new Error('Users table not found');

// TODO: Put this in a try/catch

USERS.insert({
  name: 'Mary',
  age:   22,
  email: 'mary@gmail.com'
})
```

# Update
There are several ways to update a record.
```javascript
// Obtain a record from the database
const records = JOHN.find()
const record = records[0]
record.set('age', 20).save() // IMPORTANT: Without calling .save(), the change won't be committed to the database
```

# Subscribe
You can subscribe to fetch or update queries but not delete

You can subscribe to a `Query` or an `RDBRecord`

These can emit 3 events. `added` `updated` and `removed` 
```javascript
JOHN.subscribe()

JOHN.on('update', ( item, resultSet ) => {
  console.log('John was updated');
})
JOHN.on('added', ( item, resultSet ) => {
  console.log('A new John was added');
})

// All events follow the above format

// Or obtain a record and subscribe only to one record.

const records = JOHN.find()
const record = records[0]

record.subscribe()

record.on('update', ( item ) => {
  console.log('John was updated');
})
record.on('removed', ( item ) => {
  console.log('John was removed');
})
```