All the commands shown in this document have been tested in a Ubuntu18.04 machine.

## Software requirements - Preparing the machine for Docker
To download/fetch new versions of packages existing on the machine:

```console
$ sudo apt update
$ sudo apt upgrade
```
*curl* is a tool used in command-line interfaces and scripts to transfer data. To install *curl* on the machine:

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

## Downloading the Docker images of CoExp

To download the docker image that contains the back-end of the CoExp Webpage:
```console
$ sudo docker pull soniaruiz/coexp:r-lite
```

To download the docker image that contains the UI or front-end of the CoExp Webpage:
```console
$ sudo docker pull soniaruiz/coexp:ui
```

## Using Docker-Composer to build the docker images

Use the following command to execute both images of CoExp together:
```console
$ sudo docker-compose up
```

To test whether the execution has been correct: 
1. By command (these commands should return a raw-formatted response):
```console
$ curl "http://localhost:80/"
$ curl "http://localhost:8800/getNetworkCategories"
```

2. To test it by using the browser, type the following URL into the address bar:
```console
http://localhost:80/
```

If everything has gone as expected, you should now be able to visualize your dockerized version of the CoExp webpage in your browser.