Below are some basic Docker commands. More complete information is available on the [Docker website](https://docs.docker.com/).

# Container management

Create and run the search-gov app and all its required services in containers:

    $ docker compose up

Stop and remove containers and networks:

    $ docker compose down

Restart the a service:

    $ docker compose restart app

# Running commmands in containers

Execute a command in a running container:

    $ docker compose exec app ...

Access the Rails console:

    $ docker compose exec app bundle exec rails c

Fire up a bash shell within a container:

    $ docker compose exec app bash

# General info

View stats on running containers:

    $ docker stats

List containers:

    $ docker compose ps

List images:

    $ docker image ls

List networks:

    $ docker network ls

View Docker disk usage:

    $ docker system df --verbose

# Housekeeping

Remove stopped containers, dangling images, unused networks, etc.

    $ docker system prune

## Recreate an Elasticsearch cluster (useful for restarting a trial license)

1. Shut everything down:

    `$ docker compose down (or Ctrl-C)`
    
1. Force-remove the relevant Elasticsearch container:

    `$ docker compose rm -f elasticsearch6`
    
1. Remove the relevant Elasticsearch volume:

    `$ docker volume rm search-gov_es_6_data`
    
1. Start everything up again:

    `$ docker compose up`
    
1. Verify that a new license has been applied:
```
    $ curl localhost:9200/_license
    {
      "license" : {
        "status" : "active",
        "type" : "trial",
        ...
      }
    }
```

# Troubleshooting

## Container exited with code 137
Exit code 137 indicates that a container was killed after it ran out of memory. This can usually be resolved by increasing the memory allotted to your Docker containers (in Docker Desktop: Preferences > Resources > Advanced).

## Burn it all down and start from scratch

NOTE: The commands below will take quite a while to run. Use only when under extreme duress.

    # Purge data stored in Docker volumes:
    $ docker compose down -v

    # Recreate the images w/o using caches
    $ docker compose build --no-cache 

    # Recreate containers
    $ docker compose up --force-recreate