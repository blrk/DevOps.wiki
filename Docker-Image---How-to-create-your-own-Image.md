### Run a container
```
$ docker run -itd alpine sh
Unable to find image 'alpine:latest' locally
latest: Pulling from library/alpine
df20fa9351a1: Pull complete 
Digest: sha256:185518070891758909c9f839cf4ca393ee977ac378609f700f60a771a2df
e321
Status: Downloaded newer image for alpine:latest
534cbeb5fb14e87d0843748e34ea27a1ef529222413d00ac0fe3ace9f5049582
```
### List the running container
```
$ docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED        
      STATUS              PORTS               NAMES
534cbeb5fb14        alpine              "sh"                About a minute 
ago   Up About a minute                       sleepy_mestorf
```
### connect to the container
```
$ docker attach 53
/ # cat /etc/os-release 
NAME="Alpine Linux"
ID=alpine
VERSION_ID=3.12.0
PRETTY_NAME="Alpine Linux v3.12"
HOME_URL="https://alpinelinux.org/"
BUG_REPORT_URL="https://bugs.alpinelinux.org/"
```
```
/ # vi /etc/os-release 
/ # cat /etc/os-release 
NAME="Alpine Linux"
ID=alpine
VERSION_ID=3.12.0
PRETTY_NAME="Alpine Linux v3.12"
HOME_URL="https://alpinelinux.org/"
BUG_REPORT_URL="https://bugs.alpinelinux.org/"
#blrk added a line
```