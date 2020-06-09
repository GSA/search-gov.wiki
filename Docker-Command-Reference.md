Below are some basic Docker commands. More complete information is available on the [Docker website](https://docs.docker.com/).

# Container management

Create and run the search-gov app and all its required services in containers:

    $ docker-compose up

Stop and remove containers and networks:

    $ docker-compose down

Restart the a service:

    $ docker-compose restart app

# Running commmands in containers

Execute a command in a running container:

    $ docker-compose exec app ...

Access the Rails console:

    $ docker-compose exec app bundle exec rails c

Fire up a bash shell within a container:

    $ docker-compose exec app bash

# General info

View stats on running containers:

    $ docker stats

List containers:

    $ docker-compose ps

List images:

    $ docker image ls

List networks:

    $ docker network ls

View Docker disk usage:

    $ docker system df --verbose

# Housekeeping

Remove stopped containers, dangling images, unused networks, etc.

    $ docker system prune

Purge data stored in Docker volumes:

    $ docker-compose down -v