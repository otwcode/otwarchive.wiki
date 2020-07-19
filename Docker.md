**Note: This page is a work in progress!** See [#3863](https://github.com/otwcode/otwarchive/pull/3863).

[Docker](https://www.docker.com) is a container platform that makes it easier to start a development environment with all the required dependencies. This is an alternative to using virtual machines (such as Vagrant).

# Initial Setup
## Dependencies
To start you only need to have _git_ and _docker_ installed. Everything else will be done via Docker itself.

1. [Install Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
2. [Install Docker](https://docs.docker.com/get-docker/)

## Get the Code
[Clone the repository](https://github.com/otwcode/otwarchive/wiki/Development-Environment#Clone_the_GitHub_repository).

## Database Password
For security, you should modify the default database password before starting your local environment, unless you trust your firewall and everyone on your local network.

1. In config/database.docker.yml, change the default DB password ("change_me").
2. In docker-compose.yml, change the MySQL root password to the same value (also default "change_me").

## Initialization
From the repository root, run the initialization script:
```sh
./docker-init.sh
```
This will pull and build all required docker images, then copy all the required configuration files and run all the initialization tasks (setting up the DB, indexing search, etc.)

## Start Application
```sh
docker-compose up
```