The `salt` scripts used to deploy and initialise Jupyterhub using Docker containers on a Ubuntu VM are the following:

* `packages.docker-engine` - Takes care of the Docker-Engine installation by making sure the required packages `apt-transport-https`, `ca-certificates` and `linux-image-extra` are installed, adding the Docker repository and installing the `docker-engine` package. After that it also makes sure that the Docker daemon is running.
* `packages.docker-compose` - Downloads the latest version of Docker-Compose and installs it. Docker-Compose is needed for Jupyterhub to spawn Docker containers.
* `service.jupyterhub` - Pulls the GitHub repo containing all files required to run Jupyterhub and starts the Hub.