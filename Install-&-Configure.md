# 1 Remove boot2docker / docker on OSX 10.11.6 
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

    $ service docker status
    -bash: service: command not found
    rwooui-MacBook-Pro:~ rwoo$ docker info
    Containers: 0
     Running: 0
     Paused: 0
     Stopped: 0
    Images: 0
    Server Version: 1.12.1
    Storage Driver: aufs
     Root Dir: /var/lib/docker/aufs
     Backing Filesystem: extfs
     Dirs: 0
     Dirperm1 Supported: true
    Logging Driver: json-file
    Cgroup Driver: cgroupfs
    Plugins:
     Volume: local
     Network: bridge null host overlay
    Swarm: inactive
    Runtimes: runc
    Default Runtime: runc
    Security Options: seccomp
    Kernel Version: 4.4.20-moby
    Operating System: Alpine Linux v3.4
    OSType: linux
    Architecture: x86_64
    CPUs: 4
    Total Memory: 1.952 GiB
    Name: moby
    ID: VF6J:S34A:4B2K:YPL6:UKRS:WUBK:WE6Y:RN4L:G3HG:A7FE:7CME:7KG7
    Docker Root Dir: /var/lib/docker
    Debug Mode (client): false
    Debug Mode (server): true
     File Descriptors: 16
     Goroutines: 27
     System Time: 2016-09-25T13:46:20.623219979Z
     EventsListeners: 1
    No Proxy: *.local, 169.254/16
    Registry: https://index.docker.io/v1/
    Insecure Registries:
     127.0.0.0/8

# 3 Install Tensorflow with docker