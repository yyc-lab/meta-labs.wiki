# Project Structure
There are two pieces of the project that are linked but run independently
1) An Express API server for communicating to the database
2) A Webpack dev server for building the frontend

The webpack dev server is embedded in the frontend directory, and puts the results of the build into `frontend/build`.
The Express server responds to `/api` requests, and sends out the built React assets from `frontend/build` to all other requests.
Once the React assets are built, the webpack server doesn't technically need to keep running. It is super useful for hot reloading though, so better to keep it going.

# Environment Variable Setup
Within the repo is a `.env.sample` file. Duplicate it into a new file called `.env`. Anywhere that there is something in angle brackets (eg. `<USERNAME>`) you will need to fill if with information specific to you.

Since this project interacts with the Github API, you will need to register an app with Github under your account to develop locally. Set one up by following these instructions:
1. Go to https://github.com/settings/applications/new
2. Fill out the form with the following:
	- Application Name: Meta-Labs
	- Homepage URL: http://localhost:3030
	- Application Description: Lighthouse Labs YYC Meta Labs Project
	- Authorization callback URL: http://localhost:3030/auth/github/callback
3. Submit the form
4. In the page you are redirected to, there is a `Client ID` and `Client Secret`. Copy those into your `.env` file into the appropriate fields. **DO NOT SHARE THESE WITH PEOPLE OR COMMIT THEM TO THE REPO**

# Dev Server Setup
There are two main ways of getting started with the reposity.

## Option 1: Docker & Docker Compose
Docker is a technology that lets you run applications inside containers (basically a much more lightweight Vagrant/VM).
### Pros
- the database is set up for you
- you don't need to set up Node on your computer
- you get access to PGWeb, a web interface into the database
### Cons
- learning curve with a new technology
- it takes awhile to get a feel for troubleshooting, especially for hot-reloading issues

To go with this option, follow this link: [Getting Started With Docker](getting-started-with-docker)

## Option 2: Local Installation using Node & NPM
This is the more traditional way of running a development environment, where everything is running directly on your computer.
### Pros
- No new tech to learn
### Cons
- You'll have to get PostGres up and running yourself
- Since your computer is not the same as everyone else's, you can run into unexpected bugs

To go with this option, follow this link: [Getting Started with NPM](getting-started-with-NPM)
