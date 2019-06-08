There are three main repositories: resource-website (this repository), [resource-website-backend](https://github.com/A-Team-Rowan-University/resource-website-backend), and [resource-website-frontend](https://github.com/A-Team-Rowan-University/resource-website-frontend).

### Resource Website Frontend
This contains the Elm source code and static assets for the frontend that gets sent to people's web browsers.

### Resource Website Backend
This contains the Rust source code for the webdev_lib. It has the database interaction, business logic, and core data structures.

### Resouce Website
This has everything required for actually running the frontend and backend. This includes a Rust binary to run the API with webdev_lib and configuration for Caddy to host the frontend. It also has Dockerfiles for both the frontend and backend that handles compiling the source code and running it. The docker-compose file in the root sets up all the containers and gets them talking.