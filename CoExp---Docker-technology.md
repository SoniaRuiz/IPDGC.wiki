# CoExp + Docker

All the commands shown in this document have been tested in a Ubuntu18.04 machine.

## Software requirements
To download/fetch new versions of packages existing on the machine:

```console
$ sudo apt update
$ sudo apt upgrade
```
*curl* is a tool used in command lines or scripts to transfer data. To install it on the machine:

```console
$ sudo apt install curl
$ sudo curl --version
```

To install, start and enable Docker on the machine:

```console
$ sudo apt install docker.io
$ sudo systemctl start docker
$ sudo systemctl enable docker
$ sudo docker --version
```

Finally, to install Docker-compose (more info [here](https://www.digitalocean.com/community/tutorials/how-to-install-docker-compose-on-ubuntu-18-04)):
```console
$ sudo curl -L https://github.com/docker/compose/releases/download/1.21.2/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
$ sudo chmod +x /usr/local/bin/docker-compose
$ docker-compose --version
```

## Download Docker images of CoExp

To download the docker image that contains the back-end of the CoExp Webpage:
```console
$ sudo docker pull soniaruiz/coexp:r-lite
```

To download the docker image that contains the UI or front-end of the CoExp Webpage:
```console
$ sudo docker pull soniaruiz/coexp:ui
```