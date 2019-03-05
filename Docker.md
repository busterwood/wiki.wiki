Docker is a lightweight VM system, originally for Linux, now supported natively in Window 10/Server 2016.

Docker for Windows allows you to run *either* Linux container or Windows native containers, but not both at the same time.  You can setup the [Windows Sub-system for Linux with Docker support](https://nickjanetakis.com/blog/setting-up-docker-for-windows-and-wsl-to-work-flawlessly) so you can use docker from Ubuntu, for example. 

## Images

Images are files containing stopped VMs.  Internally, each image has one or more *layers*.  
* Images and layers are created using the `docker image build [-t tag:value] folder` command.
* List installed images with `docker image ls [-a]`
* Remove an image with `docker rm [-f] image-name|image-hash`
* Push an image to [docker.io](https://docker.io) with `docker push user/image:tag`
* Pull an existing image from [docker.io](https://docker.io) with `docker pull image:tag`

### Dockerfile

Images are built using a `Dockerfile` which is part of your source code (add to git).
Commands in the `Dockerfile` add *layers* to the *image*.  
You can use [multi-stage builds](https://docs.docker.com/develop/develop-images/multistage-build/) to keep image sizes small, i.e. avoid storing build-time tools and files in the final run-time image.

## Containers

Containers are running *images*.  You can:
* start a new container using `docker container run [--name name] [-it|-d] image:tag [command]`
* stop a container with `docker container stop container-name`
* list containers with `docker container ls [-a]`
* run a command in an existing container with `docker container exec [-it] container-name command`
* delete a container with `docker container rm container-name`

### Restart policies

Containers can have a restart policy set on them, currently, there are three policies:
* `always` - restarted whenever stopped, including when the docker daemon restarts.
* `unless-stopped` - restarted whenever stopped, but **not** auto-started when docker restarts.
* `on-failed`- restarts if the container exits with a non-zero exit code.  Also auto-started when docker restarts.

The restart policy can be set when the container starts with `docker container run [--name name] --restart [always|unless-stopped|on-failed] [-it|-d] image:tag [command]`