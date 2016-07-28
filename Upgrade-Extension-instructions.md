## Upgrading the Hub image

To upgrade the version of Jupyterhub on the Hub image the version/tag of the parent Docker image must be changed. The `Dockerfile.jupyterhub` needs to be modified. Modify this line in the file:

`FROM jupyterhub/jupyterhub-onbuild:0.6.1`

and change the `0.6.1` tag which shows which version of Jupyterhub is the image currently using. If no tag is specified, then the tag `latest` is automatically used. 

## Upgrading and extending the Notebook image

Since the Jupyter Notebook image extends directly `jupyterhub/singleuser`, the `latest` version will always be used (the tags follow the same principle as the Hub image). To add additional Python libraries or any other extensions for the notebook, add `RUN *command to install extension*` lines above `CMD ["sh", "/srv/singleuser/systemuser.sh"]` and below `RUN USER_ID=65000 USER=systemusertest sh /srv/singleuser/systemuser.sh -h && userdel systemusertest`. 