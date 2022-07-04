# Initializing a Node.js + Typescript + Express project

## Project directory
```
mkdir <PROJECT_DIR>
cd <PROJECT_DIR>
```

## Initialize the project
```
npm init -y      # Initialize a node project
npm i -g yarn    # Install yarn package manager globally

# In case of not having "running scripts permission" when running yarn
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy Unrestricted
```

## Install modules needed for development
```
yarn add -D typescript @types/express @types/node
yarn add -D concurrently nodemon
```

## Initialize the typescript configuration file `tsconfig.json`
```
npx tsc --init
```

## Dependencies for minimal express projects
```
yarn add dotenv express
```

## Edit configurations in tsconfig.json
```
"target" : "es2020",   // your target JS version for compatibility of the compiled code
"outDir" : "./dist",
```


## VSCode build configuration
Go to menu `terminal` -> `Configure default build task` and choose `tsc: watch`.  
Then, go to `terminal` -> `Run build task` (or `Ctrl+Shift B`).  


## Edit `package.json`
Add the following entries to the `scripts` section to built, run and run in development mode the server.
```
...
  "scripts": {
    "clean": "tsc --build --clean",
    "build": "tsc",
    "start": "tsc && node dist/src/server.js",
    "dev": "concurrently \"npx tsc --watch\" \"nodemon -q dist/index.js\""
  }
...
```

## To run the server

In development mode:
```
yarn run dev
```

In production mode:
```
yarn run start
```


# External links
[How to set up TypeScript with Node.js and Express](https://blog.logrocket.com/how-to-set-up-node-typescript-express/)  
[The Ultimate Guide to setting up Node.js with TypeScript and Express](https://ultimatecourses.com/blog/setup-typescript-nodejs-express)  
[How to Use TypeScript With Your Node.js Project](https://www.makeuseof.com/nodejs-typescript-project/)  
[yarn cli](https://classic.yarnpkg.com/en/docs/cli/)  
[Markdown cheat sheet](https://www.markdownguide.org/cheat-sheet/)  


