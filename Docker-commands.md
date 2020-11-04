list docker local images
```
sudo docker images
```
run container 
```
sudo docker run  mozilla 
```
run docker interactive with terminal
```
sudo docker run -it mozilla 
```
dist docker containers 
```
my@my-pc:~$ sudo docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS                    NAMES
8e67937e3f76        mozilla           "/bin/bash"         26 minutes ago      Up 26 minutes       0.0.0.0:5002->5002/tcp   amazing_payne
```
loading image:
```
docker load < busybox.tar.gz
```
mount external address to /srv in docker storage:

--mount type=bind,source=$HOME,target=/mounted
```

sudo docker run  -it --mount type=bind,source=/home/usr/Desktop/app,target=/srv  mozilla
```
run multiple terminal with same container
```
docker exec -it <container> bash
```
run with gui support
```
xhost local:root

sudo docker run  -it -e DISPLAY=$DISPLAY  -v /tmp/.X11-unix:/tmp/.X11-unix:rw --mount type=bind,source=/home/usr/Desktop/app,target=/srv  mozilla 
```
resize shared memory 
```
--shm-size 8G
```
make docker image from docker file wuth custom image name
```
mkdir dockerdir
nano dockerdir/dockerfile
write these into file and save changes

FROM labelimage:latest as base

run this command
```
docker build -t image_name dockerdir/
```

# Run Docker commands without sudo

##### 1. Add the `docker` group if it doesn't already exist

```console
$ sudo groupadd docker
```

##### 2. Add the connected user `$USER` to the docker group

Optionally change the username to match your preferred user.

```console
$ sudo gpasswd -a $USER docker
```

##### 3. Restart the `docker` daemon

```console
$ sudo service docker restart
```

If you are on Ubuntu 14.04-15.10, use `docker.io` instead:

```console
$ sudo service docker.io restart
```
##### 4. save changes to a new image

```console
$ sudo docker commit [container_id] [new_image_name]
```
##### 5. save docker image

```console
$ sudo docker save myimage:latest | gzip > myimage_latest.tar.gz
```
##### 6. run your own new image

```console
$ sudo nvidia-docker run -it myimage:latest
```

