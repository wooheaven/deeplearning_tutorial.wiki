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

    $ docker info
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

# 3 Install Tensorflow with docker (CPU Binary image plus source code)
https://www.tensorflow.org/versions/r0.10/get_started/os_setup.html#docker-installation

    $ docker pull gcr.io/tensorflow/tensorflow:latest-devel
    latest-devel: Pulling from tensorflow/tensorflow
    
    759d6771041e: Pull complete 
    8836b825667b: Pull complete 
    c2f5e51744e6: Pull complete 
    a3ed95caeb02: Pull complete 
    bae0b76c8a33: Pull complete 
    2da09223fb42: Pull complete 
    43596505e136: Pull complete 
    7547d101bf4e: Pull complete 
    4c3f9ea22d7e: Pull complete 
    23da1c9389dc: Pull complete 
    82221591c552: Pull complete 
    4a77992a0d55: Pull complete 
    111ab65a81aa: Pull complete 
    97f59b70f21a: Pull complete 
    e4c5d04b07c8: Pull complete 
    Digest: sha256:8271d3596554c0bee4ef78177bf7f98063b22046ac302827243317499e087f6c
    Status: Downloaded newer image for gcr.io/tensorflow/tensorflow:latest-devel
    
    $ docker images
    REPOSITORY                     TAG                 IMAGE ID            CREATED             SIZE
    gcr.io/tensorflow/tensorflow   latest-devel        c3efccc5f94f        5 months ago        2.38 GB

    $ docker run -it -p 8888:8888 --name tensorflow gcr.io/tensorflow/tensorflow:latest-devel

    $ root@0ff1a7fde370:~#

    Ctrl + P + Q

    $ docker ps
    CONTAINER ID        IMAGE                                       COMMAND             CREATED             STATUS              PORTS                              NAMES
    0ff1a7fde370        gcr.io/tensorflow/tensorflow:latest-devel   "/bin/bash"         5 minutes ago       Up 5 minutes        6006/tcp, 0.0.0.0:8888->8888/tcp   tensorflow

    $ docker exec -it tensorflow bash
    
    root@0ff1a7fde370:~# ps -a
      PID TTY          TIME CMD
       30 ?        00:00:00 ps