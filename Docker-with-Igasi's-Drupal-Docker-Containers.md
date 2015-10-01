Igasi is creating some niche Drupal containers based on CentOS.

Here my little personal wiki to use one of those Docker-Containers in Linux Mint.

# Install Docker
First install these:

```
sudo apt-get update
sudo apt-get install git
sudo apt-get install apparmor lxc cgroup-lite
```

Here a tutorial why to install these packages:
https://www.cloudsigma.com/manage-docker-resources-with-cgroups/


Do the installation as described in
https://docs.docker.com/installation/ubuntulinux/

```
sudo apt-get install docker.io
sudo service docker.io start
```

Also it is recommended to create the Docker Group:
https://docs.docker.com/installation/ubuntulinux/#create-a-docker-group

# Hello World Docker

´´´
sudo docker run hello-world
# respositories installed
sudo cat /var/lib/docker/repositories-aufs | python -m json.tool
´´´

