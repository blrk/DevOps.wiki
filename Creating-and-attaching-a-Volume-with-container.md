### create a volume
```
$ docker volume create app-data
app-data
```
### attach a volume 
$ docker run -it --name demo -v app-data:/mnt alpine /bin/sh
/ # cd /mnt/
/mnt # touch hello.txt
/mnt # touch mydile.txt
/mnt # ls
hello.txt   mydile.txt
/mnt # 
```
```
exit
```
$ docker ps -a
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS                     PORTS               NAMES
c9fe13a401c8        alpine              "/bin/sh"           6 minutes ago       Exited (0) 3 minutes ago                       demo
```



