# Using npm

`npm install reactive-db@latest -s`

**Note**: Currently, installation from NPM isn't available until the build is passing.

***

In your file where you want to interface with the database;

```javascript
import { RDatabase } from 'reactive-db';
import { DatabaseError } from 'reactive-db';
import { userSchema } from '../schemas';

try {

  const database = new RDatabase( {
    schemas:   [userSchema],
    directory: './database/'
  } )

} catch ( error ) {

  if ( error instanceOf DatabaseError ) console.warn( error.message )
  else console.error( error.message )
}
```

You must pass in a directory to the parameters. Schemas is optional however, the call will throw an error if there are no table files in that directory.