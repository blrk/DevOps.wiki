### Working with Docker Images
```
$ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
hello-world         latest              4ab4c602aa5e        6 weeks ago         1.84kB
```
### List all images
```
docker images -a
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
hello-world         latest              4ab4c602aa5e        6 weeks ago         1.84kB
```
### List images by name and tag
### pull an Image
```
$ docker pull alpine:3.6
$ docker pull alpine:3.7
$ docker pull alpine:3.8
$ docker pull alpine:3.9
```
```
$ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
alpine              3.9                 78a2ce922f86        3 months ago        5.55MB
alpine              3.8                 c8bccc0af957        6 months ago        4.41MB
hello-world         latest              bf756fb1ae65        7 months ago        13.3kB
alpine              3.6                 43773d1dba76        17 months ago       4.03MB
alpine              3.7                 6d1ef012b567        17 months ago       4.21MB
```
