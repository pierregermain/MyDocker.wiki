Igasi ha creado unos contenedores basados en CentOS para ejecutar Drupal.

Expongo aquí mi pequeño wiki personal usando *Linux Mint* basado en Ubuntu.

# Instalar Docker
Yo instalé antes que nada lo siguiente, quizás no haga falta pero se supone que es muy útil.

```
sudo apt-get update
sudo apt-get install git
sudo apt-get install apparmor lxc cgroup-lite
```

Aquí un tutorial que explica porque usar lxc/cgroups es práctico:
https://www.cloudsigma.com/manage-docker-resources-with-cgroups/


Ahora toca instalar docker siguiendo el siguiente manual:
https://docs.docker.com/installation/ubuntulinux/

```
sudo apt-get install docker.io
sudo service docker.io start
```

Una vez isntalado Docker recomiendo habilitar el grupo Docker en nuestra distribución:
https://docs.docker.com/installation/ubuntulinux/#create-a-docker-group

# HOla Mundo en Docker

```
sudo docker run hello-world
# respositories installed
sudo cat /var/lib/docker/repositories-aufs | python -m json.tool
```

