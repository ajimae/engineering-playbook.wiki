## Whitespaces
1. After leading a parenthesis, in functions and conditionals.
```javascript 
 if (a === b) {
   return true;
 }

 eventHandler = (event) => {
   return event;
 }

 if (a === b) {
   return true;
 } else {
   return false;
 }
```
2. In curly braces.
```javascript
 const data = { admin: true };

 import { InterfaceOne } from '../../interfaces.d';
```
3. For long method chains
```javascript
  const filteredUsers = this.users
        .filter(user => user.name.toLowerCase()
          .includes('meeky');
```
4. After adding a single line comment
 ```javascript
   // import third party libraries
   import { config } from 'dotenv';
```

5. Leave a whitespace after blocks (as shown in 1 above)

6. **No** whitespaces inside empty **brackets**[] or **parenthesis**()

## Trailing commas
1. Writing objects, function parameters, imports and arrays in block
```javascript

    import {
      authorize,
      capitalize,
      dateRange,
      toTitleCase, 
    } from '../../helpers';

    userObject = {
      roles: [],
      filteredUsers: [],
      usersWithRoles: [],
    };

   const usersWithRoles = [
     'Admin',
     'Doctor',
     'Nurse',
   ];
   
   const saveRole(
      userId,
      roleId,
      currentRole,
    ) {
       // function code
    }

```
## Trailing semi-colons
1. After variable declaration
   ```javascript 
   let users = []; 
    ```

2. After expressions
  - Examples are return statements, function calls, immediately invoked function expressions, etcetera

   ```javascript
      users.map(user => {
        return user;
      }

     alert("Hello world");
 
     // IIFE
     (function(){...A...})();
  
     const toggleValue = (value) => {
       return !value;
     }; 

   ```

3. Writing interfaces
    ```javascript
 
    export interface IUserRoleInterface {
      user: UserObject;
      toggleValue: (value: boolean) => boolean;
    }

    export interface UserObject {
      name: string;
      role: string;
      isActive: true;
    }

    ```

For more visit:
[AirBnB style guide](https://github.com/airbnb/javascript)
