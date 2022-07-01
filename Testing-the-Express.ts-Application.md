# Configuring and writing tests for an express application

## Adding dependencies
|Command|Function|
|--|--|
|`yarn add mocha @types/mocha -D`          |Testing framework               |
|`yarn add chai chai-http @types/chai -D`  |Assertion libraries             |
|`yarn add ts-node -D`                     |For transpiling typescript files|
|`yarn test`                               |Run the tests                   |

## Create folder for test files and write tests
```
mkdir tests
```

## Configure application test
Edit the `scripts` section of `package.json`:
```
...
  "scripts": {
    "test": "mocha --require ts-node/register tests/*.ts --timeout 10000 --exit",
    ...
  }
...
```


## Run the tests
```
yarn test
```


## References
[Testing A Node/Express Application With Mocha & Chai](https://asciidev.medium.com/testing-a-node-express-application-with-mocha-chai-9592d41c0083)  
[Test a Node RESTful API with Mocha and Chai](https://www.digitalocean.com/community/tutorials/test-a-node-restful-api-with-mocha-and-chai)  


