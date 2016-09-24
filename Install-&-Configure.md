# 1 Remove docker on OSX 10.11.6
https://therealmarv.com/how-to-fully-uninstall-the-offical-docker-os-x-installation/

# 2 Install docker on OSX 10.11.6
https://docs.docker.com/docker-for-mac/

    $ docker --version
    Docker version 1.12.1, build 6f9534c

    $ docker-compose --version
    docker-compose version 1.8.0, build f3628c7

    $ docker-machine --version
    docker-machine version 0.8.1, build 41b3b25

    $ docker version
    Client:
     Version:      1.12.1
     API version:  1.24
     Go version:   go1.7.1
     Git commit:   6f9534c
     Built:        Thu Sep  8 10:31:18 2016
     OS/Arch:      darwin/amd64

    Server:
     Version:      1.12.1
     API version:  1.24
     Go version:   go1.6.3
     Git commit:   23cf638
     Built:        Thu Aug 18 17:52:38 2016
     OS/Arch:      linux/amd64

    $ docker ps -a
    CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES

    $ docker images
    REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE

# 3 Install Tensorflow with docker