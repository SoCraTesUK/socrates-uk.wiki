## Useful Commands

View running images:

`$ docker images`

View running docker container:

`$ docker ps -a`

Kill a docker container:

`$ docker kill <processId>`

Run a docker image inside an **interactive shell**:

`$ docker run --rm -i -t <imageId> sh`

Build a docker file:

`$ docker build <directoryOfYourDockerFile> --tag=<YourTagName>`