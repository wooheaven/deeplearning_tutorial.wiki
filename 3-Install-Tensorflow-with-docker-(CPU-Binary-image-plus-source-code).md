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