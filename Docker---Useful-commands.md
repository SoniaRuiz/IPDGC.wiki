# Docker - Useful commands

This page contains a list with some of the most common commands of Docker.
  
  To download a Docker image from Docker Hub:
```console
$ sudo docker push repository/name:tag
```

To run the image *name:tag*. The flag **--rm** indicates to remove the container after stopping the image; whereas the flag **-p** indicates the port on which we want to expose the execution of the image:
```console
$ sudo docker run --rm -p 8500:80 name:tag
```

To list all docker images that are available in our local:
```console
$ sudo docker images
```

To remove the image *image_name*:
```console
$ sudo docker image rm image_name
```

To remove all orphaned images:
```console
$ sudo docker rmi $(sudo docker images -f dangling=true -q)
```

To list all current containers:
```console
$ sudo docker ps
```

To list all stopped containers:
```console
$ sudo docker ps -a 
```

To remove all orphaned containers:
```console
$ sudo docker rm $(sudo docker ps -a -q)
```

To enter inside a container in execution:
```console
$ sudo docker exec -it name_container /bin/sh
```


