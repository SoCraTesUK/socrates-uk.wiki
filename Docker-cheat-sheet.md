## Useful Commands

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

