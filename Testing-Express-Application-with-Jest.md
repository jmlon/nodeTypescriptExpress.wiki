

# Installing the libraries
| Libraries | Purpose |
|--|--|
|`yarn add -D jest @types/jest`           |Jest library and its typescript types|
|`yarn add -D ts-jest`                    |Jest preprocessor to transpile typescript|
|`yarn add -D supertest @types/supertest` |For testing http web-services|

# Create the `jest.config.ts` configuration
```
npx jest --init
```

Content of `jest.config.ts`:
```
import type { Config } from '@jest/types';

// Sync object
const config: Config.InitialOptions = {
    verbose: true,
    transform: {
        '^.+\\.tsx?$': 'ts-jest'
    },
};

export default config;
```

# Define the test script in `package.json`
```
{
  ...
  "scripts": {
    "test" : "jest",
    ...
  }
  ...
}
```

# Write the tests
Test programs go in the folder `./tests`.  
Test files should be named `./[SRC_FOLDER]/[SRC_FILE].test.ts`


# Run Jest tests
```
yarn test
```
or also
```
npx jest
```

# Documentation
[Jest Documentation](https://jestjs.io/docs/getting-started)  
