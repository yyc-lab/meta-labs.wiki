:construction: Under construction :construction: 

# Stage 1: Install the Required Tools
You will need to install the following on your computer
- Docker - installation instructions https://docs.docker.com/v17.09/engine/installation/
- Docker Compose - installation instructions https://docs.docker.com/compose/install/

# Stage 2: Fill out the environment variables
Within the repo is a `.env.sample` file. Duplicate it into a new file called `.env`. Anywhere that there is some in angle brackets (eg. <USERNAME>) you will need to fill if with information specific to you.

# Stage 3: Build the containers
There is a `Dockerfile` in the root of the repository. This tells Docker what steps are needed in order to build the container.
There is also a `docker-compose.yml` in the root of the repository. This is used to 'orchestrate' containers - making multiple containers work together. This is great for getting databases, servers, and frontends all to start up at the right times.
To build the containers, all you have to do is run this command:  `docker-compose build`

# Stage 4: Running the containers
To start all of the containers needed to get your app running, run the following command: `docker-compose up`.
The first time it runs it'll take awhile, since it'll have to get the database going. After that, it's doesn't take long.

***

# Extras

## Bash Helpers
Run `source bashhelpers.sh` to get some useful command line tools:
- `dcb` == `docker-compose build` - builds your docker containers
- `dcd` == `docker-compose down` - turns off containers and network
- `dcrr` == `docker-compose run remove server` - for running a command within the server (e.g. `dcrr bash` or `dcrr npm start`)
- `dcu` == `docker-compose up` - spins up docker environment
- `dcrs` == `docker-compose restart` - restarts the containers

## PGWeb

When running the server with `docker-compose up` or `dcu`, a web interface is available into your database.
You can see it in the browser at `localhost:8081`.
