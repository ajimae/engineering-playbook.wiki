# Frsc Api Documentation

This documentation specifies how the frsc service can be integrated or used into another service. The frsc service exposes a method/function that accepts an object with valid `frscNumber`, `name` and `data of birth` and returns a json response with some specific keys like `firstName`, `lastName`, `frscNumber`, `issuedDate`, `expiryDate` etc.

### Implementable method

```js
// Example

import getFrsc from "getFrscModule";

const reqPayload = {
  frscNumber: "A45761408AGB",
  name: "John Doe",
  dateOfBirth: "1994-10-02",
};

async function fetchCustomerFrscDetails(reqPayload) {
   // call the imported method
   const frscData = await getFrsc(reqPayload);
   
   return frscData;
}
```

### Response Data
Once a request is initiated and everything goes on well without errors then the response data should looks like the sample data below:

```json
{
  "frsc": {
    "success": true,
    "frscNumber": "DDA01495AA01",
    "address": "*****",
    "applicationFirstIssuedDate": "*****",
    "applicationIssuedDate": "2018-10-21:",
    "applicationExpiryDate": "2023-12-25",
    "dateOfBirth": "1992-12-25",
    "disability": "*****",
    "stateOfIssuance:": "Lagos",
    "firstName": "John",
    "surname": "Doe",
    "gender": "Male",
    "photo": "*****",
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

