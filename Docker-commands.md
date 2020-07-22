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
```
sudo docker run  -it --mount type=bind,source=/home/usr/Desktop/app,target=/srv  mozilla
```
run multiple terminal with same container
```
docker exec -it <container> bash
```