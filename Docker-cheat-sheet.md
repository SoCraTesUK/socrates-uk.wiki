## Useful Commands

**IF YOU ARE HAVING TROUBLE WITH BOOT2DOCKER, YOU MAY WANT TO EXPORT YOUR DOCKER ENVIRONMENT VARIABLES:**

`export DOCKER_HOST=tcp://192.168.59.103:2376`

`export DOCKER_CERT_PATH=/Users/<YOURUSERNAME>/.boot2docker/certs/boot2docker-vm`

`export DOCKER_TLS_VERIFY=1`

**Boot2Docker HOST:**

`192.168.59.103`

View running images:

`$ docker images`

View running docker container:

`$ docker ps -a`

Kill a docker container:

`$ docker kill <containerId>`

Remove a inactive docker container

`$ docker rm <containerId>` 

Run a docker image inside an **interactive shell**:

`$ docker run --rm -i -t <imageId> sh`

Build a docker file:

`$ docker build <directoryOfYourDockerFile> --tag=<YourTagName>`