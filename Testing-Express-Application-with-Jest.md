

# Installing the libraries
```
yarn add -D jest ts-jest @types/jest
```

# Create the `jest.config.ts` configuration
```
jest --init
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

# Run Jest tests
```
yarn test
```

# Documentation
[Jest Documentation](https://jestjs.io/docs/getting-started)  
