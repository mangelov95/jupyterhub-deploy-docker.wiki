Welcome to the jupyterhub-deploy-docker wiki!


## Installation description
The `salt` scripts used to deploy and initialise Jupyterhub using Docker containers on a Ubuntu VM are the following:

* `packages.docker-engine` - Takes care of the Docker-Engine installation by making sure the required packages `apt-transport-https`, `ca-certificates` and `linux-image-extra` are installed, adding the Docker repository and installing the `docker-engine` package. After that it also makes sure that the Docker daemon is running.
* `packages.docker-compose` - Downloads the latest version of Docker-Compose and installs it. Docker-Compose is needed for Jupyterhub to spawn Docker containers.
* `service.jupyterhub` - Pulls the GitHub repo containing all files required to run Jupyterhub and starts the Hub.

**Upgrading the Hub image**

First, do `docker-compose down` to stop the Jupyterhub and remove all deployed containers.

To upgrade the version of Jupyterhub on the Hub image the version/tag of the parent Docker image must be changed. The `Dockerfile.jupyterhub` needs to be modified. Modify this line in the file:

`FROM jupyterhub/jupyterhub-onbuild:0.6.1`

and change the `0.6.1` tag which shows which version of Jupyterhub is the image currently using. If no tag is specified, then the tag `latest` is automatically used. 

After the all changes have been made execute `make build` in the directory where the file `Dockerfile.jupyterhub` is. 

Execute `docker-compose up -d` (`-d` is for detached execution) to start Jupyterhub back again.

**Upgrading and extending the Notebook image**

First stop Jupyterhub and remove all existing containers by executing `docker-compose down`. That way it is ensured that some of the users with existing created containers will not stay on the previous older version of the Notebook image. 

Since the Jupyter Notebook image extends directly `jupyterhub/singleuser`, the `latest` version will always be used (the tags follow the same principle as the Hub image). To add additional Python libraries or any other extensions for the notebook, add `RUN *command to install extension*` lines above `CMD ["sh", "/srv/singleuser/systemuser.sh"]` and below `RUN USER_ID=65000 USER=systemusertest sh /srv/singleuser/systemuser.sh -h && userdel systemusertest`. 

Execute `docker-compose up -d` (`-d` is for detached execution) to start Jupyterhub back again.

## Difference between jupyterhub onbuild and jupyterhub Docker images
The only difference between the jupyterhub/jupyterhub and jupyterhub/jupyterhub-onbuild images is that the onbuild one automatically loads the jupyterhub-config.py file when starting the image.