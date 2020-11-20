# Pvc Api Documentation

This documentation specifies how the pvc (personal voters' card) service can be integrated or used into another service. The pvc service exposes a method/function that accepts an object with valid `pvcNumber`, `name` and `data of birth` and returns a json response with some specific keys like `firstName`, `lastName`, `pvcNumber`, etc.

### Implementable method

```js
// Example

import getPvc from "getPvcModule";

const reqPayload = {
  pvcNumber: "A457689014080009OOPAGB",
  name: "John Doe",
  dateOfBirth: "1994-10-02",
};

async function fetchCustomerPvcDetails(reqPayload) {
   // call the imported method
   const pvcData = await pvcFrsc(reqPayload);
   
   return pvcData;
}
```

### Response Data
Once a request is initiated and everything goes on well without errors then the response data should looks like the sample data below:

```json
{
  "pvc": {
    "success": true,
    "pvcNumber": "A457689014080009OOPAGB",
    "firstName": "John",
    "lastName": "Doe",
    "otherName": "*****",
    "occupation": "*****",
    "dateOfBirth": "1995-01-22",
    "gender": "Male",
    "delimitation": "12/02/10/022",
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
    "stackTrace": "",
    "success": false,
    "error": ""
  }
}
```

It\'s importance to take note of the `success` property in both the data and error responses, this can serve as best way to determine the response gotten from the server, whether it's an error response or not.

