# Nimc Api Documentation

This documentation specifies how the nimc service can be integrated or used into another service. The nimc service exposes a method/function that accepts an object with valid `nin`, `name` and `data of birth` and returns a json response with some specific keys like `firstName`, `lastName`, `nin` etc.

### Implementable method

```js
// Example

import getNimc from "getNimcModule";

const reqPayload = {
  nin: "31396761408",
  name: "John Doe",
  dateOfBirth: "1994-10-02",
};

async function fetchCustomerNimc(reqPayload) {
   // call the imported method
   const nimcData = await getNimc(reqPayload);
   
   return nimcData;
}
```

### Response Data
Once a request is initiated and everything goes on well without errors then the response data should looks like the sample data below:

```json
{
  "nimc": {
    "success": true,
    "birthCountry": "Nigeria",
    "birthDate": "12-Apr-90",
    "birthLga": "Etiosa",
    "birthState": "lagos",
    "centralId": "*****",
    "educationalLevel": "*****",
    "email": "john.doe@mail.com",
    "firstName": "john",
    "gender": "m",
    "height": "*****",
    "maritalStatus": "*****",
    "middleName": "*****",
    "nin": "31396761408",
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

