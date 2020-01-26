# Necessary Tools
- node
- npm
- postgresql

# Database Setup
:construction: Under Construction :construction: 

# Environment Variable Setup
Within the repo is a .env.sample file. Duplicate it into a new file called .env. Anywhere that there is some in angle brackets (eg. `<Password>`) you will need to fill if with information specific to you.`

# Installing the packages
Run the following commands from the root of the repository to get all the required npm packages set up
```
$ npm i
$ (cd frontend && npm i)
```

# Starting a Development Server
Within one terminal, run `npm start` to start the API server.

Within another terminal, run `(cd frontend && npm start)` to start the webpack build server.

You should now be able to access the app at `localhost:3030`