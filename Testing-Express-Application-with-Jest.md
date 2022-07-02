

# Installing the library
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


# Documentation
[Jest Documentation](https://jestjs.io/docs/getting-started)  
