#backend

# Introduction
```markdown
-d or -detach

docker logs --since 10s 789b
--tail
--since
--from
--until

```

- By default, a container runs in isolation, and as such, it doesn’t listen for incoming connections on the machine where it is running. You must explicitly open a port on the host machine and map it to a port on the container.

**Exposing docker port for outside world**

```markdown
docker run -d -p <port on host machine> : <port to be exposed from container > <service_name>

docker run -d -p 8080:80 nginx
```

**remove stopped containers**

```markdown
# stop docker container
docker stop <hash>

# remove docker container
docker rm <hash>

# remove all stopped containers
docker container prune        // gives prompt for confirmation
docker container prune -f     // don't give prompt
```

## Creating docker images

Docker images are created using `Dockerfile` and are build using `docker build` command.

```markdown
docker build -t webserver .
docker run --rm -it -p 8082:80 webserver
```

• The `*-it*` switch allows me to stop the container using _Ctrl-C_ from the command-line • The `*–rm*` switch ensures that the container is deleted once it has stopped

```bash
# get list of all images present
docker image ls

# remove docker image
	docker image rm <image_name>
		#OR
	docker rmi <image_id>
		#OR
	docker rmi <image_name>
```

```bash
# create image
docker build -t <image_name_you_want_to_save> <directory_where_Dockerfile_is_present>

# run image
docker run --rm <image_name>

# adding tags while creating image
docker build -t <image_name>:<tag> .
docker build -t hello:1.0 .

```

It is always a good idea to include tags for basing the image on another image when creating a `Dockerfile`

- Latest version is evaluated when the image is built and **NOT** when container is run
- You are likely to run into trouble if the base image introduces a bug or breaking changes in latest version. All your build will fail.

### Environment Variables

`-e` is used to provide environment variable to a docker container

```markdown
docker run --rm -e <env_variable>=<env_variable_value> <image_name>

# Default env variable can be provided in Dockerfile
ENV variable_name = variable_value
```

### Using Volume

use `-v` to assign external volume

```markdown
docker run -v /path/to/directory
```

`Dockerfile`

```markdown
	VOLUME path/to/directory
```

### EXPOSE



EXPOSE is used for documentation purpose so that whenever someone else reads the Docker file they may know which ports needs to be exposed to outside world using `-p` switch.

```markdown
EXPOSE 80
```

### Command line access to docker container

```markdown
docker exec -it <container_id> /bin/sh
OR
docker exec -it <container_id> /bin/bash
```