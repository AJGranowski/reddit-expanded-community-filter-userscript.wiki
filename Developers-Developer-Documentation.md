# Toolbox

Toolbox is a shell script designed to be the main entry point for this project. In essence, all toolbox does is run commands in a temporary Docker container defined from a Docker Compose file. There are some quirks though:

## Permissions
Items created by rootfull Docker mounts will be owned by root on Linux systems. To get around this, toolbox creates these items itself and sets the owner to the current user. Toolbox does this by reading the `volumes:` entry of the docker compose file to create items on the host, and forward instructions to `Dockerfile` to create and own the matching items in the image.