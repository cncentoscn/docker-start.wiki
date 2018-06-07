**利用CONTAINER ID 和NAMES都可使用**
[root@instance-7tgaowaa ~]# docker ps
CONTAINER ID        IMAGE                    COMMAND                  CREATED             STATUS              PORTS                                      NAMES
9db678c11a08        unixhot/app-jenkins      "/bin/sh -c '/usr/bi…"   8 minutes ago       Up 8 minutes        0.0.0.0:93->22/tcp, 0.0.0.0:94->8080/tcp   jenkins-demo
e97c3076efb2        unixhot/runtime-tomcat   "/bin/sh -c '/usr/bi…"   About an hour ago   Up About an hour    0.0.0.0:89->22/tcp, 0.0.0.0:88->8080/tcp   tomcat-demo
1cb0ed0a6355        unixhot/runtime-java     "/bin/bash"              2 hours ago         Up 2 hours          8080/tcp                                   vibrant_liskov
**利用ID**
[root@instance-7tgaowaa ~]# ./docker_in.sh 9db678c11a08
[root@9db678c11a08 /]# exit
logout
[root@instance-7tgaowaa ~]# ./docker_in.sh jenkins-demo
[root@9db678c11a08 /]# 
