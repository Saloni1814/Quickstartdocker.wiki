Welcome to the Quickstartdocker wiki!
https://hub.docker.com/
docker images
docker pull ubuntu:16.04
docker images
docker images --no-trunc
mkdir quickstart
vim dockerfile
FROM ubuntu:16.04
RUN apt-get update
RUN apt-get install -y python3
LABEL maintainer="I_saloni92"
docker build .
docker image ls
docker container run helloworld:latest
docker image ls
docker container run -it --name python-container c4624d051574
cat /etc/issue
python3
exit()
vim hello.py
apt install vim
print("Hello All")
python3 hello.py
docker container ls -a
docker container run -it ubuntu:16.04
docker container ls -a
