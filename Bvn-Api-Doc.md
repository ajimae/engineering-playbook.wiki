# BVN Api Documentation

This documentation specifies how the bvn service can be integrated or used into another service. The bvn service exposes a method/function that accepts a valid bvn number and returns a json response with some specific keys like **firstName**, **lastName**, **bvn** etc.

### Implementable method

```js
// Example

import getBvn from "getBvnModule";

async function fetchCustomerBvn(bvn) {
   // call the imported method
   const bvnData = await getBvn(bvn);
   return bvnData;
}
```

### Response Data
Once a request is initiated and everything goes on well without errors then the response data should looks like the sample data below:

```json
{
  "bvn": {
    "success": true,
    "bvn": "12345678903",
    "firstName": "Jon",
    "lastName": "Doe",
    "middleName": "Smith",
    "phoneNumber": "08012345678",
    "dateOfBirth": "09-Jan-80",
    "registrationDate": "2014-09-11"
  }
}
```

### Error Response
On the other hand if everything didn't go well, a json error object containing the following attributes will be returned as the error response object. Below is the sample error object returned in an error instance.

```json
{
  "error": {
    "code": 5,
    "name": "NOT_FOUND",
    "message": "requested data was not found",
    "stackTrace": "at IncomingMessage.emit (events.js:327:22)\n' +
      '    at endReadableNT (_stream_readable.js:1220:12)\n' +
      '    at processTicksAndRejections (internal/process/task_queues.js:84:21)',",
    "error": "{'error':'BVN not found'}",
    "success": false
  }
}
```

It\'s importance to take note of the `success` property in both the data and error responses, this can serve as best way to determine the response gotten from the server, whether it's an error response or not.

