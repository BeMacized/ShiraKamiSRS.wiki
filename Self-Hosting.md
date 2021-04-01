Here you will find instructions on how to host your own instance of ShiraKamiSRS.

ShiraKamiSRS is provided as a Docker image to run as a container. It requires access to a MariaDB instance. 
The instructions below will guide you through setting up both.

## Prerequisites

The only requirement is that you have a machine with [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/install/) installed.
If you plan on exposing your instance publicly, it might be useful to have a custom domain configured with DNS records pointing to your machine.

## Setup
In this setup guide we will set up both ShiraKamiSRS and MariaDB using Docker and Docker Compose. While it certainly is not a requirement to use Docker Compose, or to run MariaDB as a Docker container, this is the route that will be taken here. In case you are looking for a setup different from this, you probably know what to do already. 

### Writing your compose file

Create a `docker-compose.yml` file and set it up as follows:
