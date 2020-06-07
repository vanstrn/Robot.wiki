## Docker Description
Docker is an program that is used to create a container to execute programs or code in a controlled environment.

### Basic Docker Execution Principle
1. Create images which are static templates of packages 
2. Use the image to create a one/many containers that execute code.

### Installation and setup
1. [Install Docker](https://docs.docker.com/get-docker/)
2. (Optional) Get a [Dockerhub](https://hub.docker.com/) account and configure environment to use it.
3. (Optional) Install [Docker Compose](https://docs.docker.com/compose/install/).
4. (Optional) Enable experimental features to use [Docker Buildx](https://docs.docker.com/buildx/working-with-buildx/).
5. (Optional) Install stuff to allow docker to use GPU resources.

## Using Docker

### Creating a Docker Image
Docker images are created by defining what packages and programs the you want in a container. This can be thought of as downloading an Operating System, usually Ubuntu, and installing the packages you want to run the program. But when built, the image will be consistent with no changes/updates which could break programs on a normal OS. 

This specification is done in a Dockerfile. Checkout an example [here](https://github.com/vanstrn/Robot/blob/master/docker/ros2-dev/Dockerfile). The following is a minimal example that outlines the most useful commands.
```
FROM ubuntu:bionic 

RUN apt-get update && \
    apt-get install -y git 

ENV ROS_INSTALL_DIR=/opt/ros/dashing

COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh
ENTRYPOINT [ "/entrypoint.sh" ]
```
- `FROM ubuntu:bionic` - All docker files start with a base image, which is usually Ubuntu or another default OS. However the base image can also be another pre-existing which you want to build on top of.
- `RUN apt-get update && \
    apt-get install -y git` - Use `RUN` to execute standard installation tasks. It is recommended that you group similar commands together in a single line, which reduces the number of 'layers' in Docker image.
- `ENV ROS_INSTALL_DIR=/opt/ros/dashing` - Set environment variables with `ENV` command.
- `COPY entrypoint.sh /entrypoint.sh` - `COPY` is used to copy files or folders from the local machine to the environment. This is useful including scripts or custom packages into the image.
- `ENTRYPOINT [ "/entrypoint.sh" ]` - Entrypoint is used to specify commands that are run when the image is first initialized.

When the Dockerfile is complete you can build the image with the following command. 

`docker build --rm -t _account_name_/_image_name_ -f path/to/dockerfile/Dockerfile path/to/build/directory`

The docker image will be created with  _account_name_/_image_name_. This is a common practice for Dockerhub. If just using image locally one can use just _image_name_ instead.

### Making a Container with a Docker Image
With an image you are now able to create containers to execute your code. This simplest way to do this is with `docker run _account_name_/_image_name_ _command_to_run_`. This will create a docker container based on the image and run the specified command. 

Launch an interactive docker container with `docker run -it _account_name_/_image_name_ bash`

By default the docker containers have little access to the computer can be run on, however permissions can be added to increase the functionality of the container. An complex run command is as follows:

```
docker run -it --rm \
		-u `id -u`:`id -g` \
		--device=/dev/ttyUSB0 \
		--gpus all \
		--network=host \
		--privileged \
		-e HOME=${HOME} \
		-e USER=${USER} \
		-v $$HOME:/home/${USER} \
		-v /dev:/dev \
		-w ${PWD} \
		_account_name_/_image_name_ \
		_command_to_run_
```
- `-it` - Runs the docker instance 'in terminal' which displays output and allows one to interact with the instance. 
- `--device` - Add the docker container access to a particular device. This can also be accomplished with `-v /dev/device_name:/dev/device_name`
- `--network=host` - Gives the container access to the same network connections as the host computer, e.g. you can use the computers internet. The network tag can also be used to connect to Docker networks; more on that later.
- `--privileged` - Gives the Docker container permissions equal to that of the user that executed the docker command.
- `-e` - Sets an environment variable
- `-v` - Mounts directories from the machine into the container. This allows the container to use them in execution. This also allows the container to modify these directories, so be wary.
- `-w` - Specifies the working directory you want the container to start in. Think of this like a `cd` command.

### Using Dockerhub
Dockerhub is a repository of public and private Docker images. It can be used a central location to pull docker images from. 

Begin by logging into a Dockerhub account in your command line.

Search for relevant images with docker search:
`docker search ros` This will search for docker images with a ros tag. For a better search experience just use the search on the Dockerhub website.

When you have found the image you want to pull, you can pull the image from the repository with `docker pull _account_name_/_image_name_:_tag_name_` Which will download the image. `_tag_name_ is optional and defaults to `latest`

You can push images to dockerhub with `docker push _account_name_/_image_name_', which will write your current image to dockerhub. Make sure you are logged into a dockerhub account in your command line.

### Running Multiple Containers with Docker Compose
Docker Compose is used to launch multiple docker containers based on a single file. Depending on how you specify this it attaches all of the containers on a single docker network allowing them to communicate between eachother.
These are yml files and will look like:

```
---
version: "2.3"
services:
  gserver:
    network_mode: host
    image: ros2-gazebo
    command:
      - /bin/sh
      - -c
      - |
          ros2 launch gazebo_ros gzserver.launch.py
    tty: true
    volumes:
      - ${PWD}:${PWD}
      - ${HOME}:/home/${USER}
    working_dir: ${PWD}

```

Run Docker Compose with `docker-compose -f path/to/file/_docker_compose_file_.yml up`

### Running Multiple Containers on multiple servers with Docker Swarm

### Cross-compiling Docker image for a different machine.

### Docker networks.
