Welcome to the MyDocker wiki!

Quick Tutorial OSX

```

App: Docker Quickstart Terminal
docker build --tag = meetup/pierre .
cat Dockerfile
FROM busybox
EXPOSE 3000
docker images
docker run <nombre> <nombre comando>

```

Para drupal:

```
# Clonamos el siguiente repo
git clone git@github.com:docker-library/drupal.git
cd drupal/7

# Desde un entorno que entienda docker
docker run --name some-drupal -p 8080:80 -d drupal
```


Opciones interesantes:

```
 -it : para interactivo
 -d : daemon
 3000:14002 : relación puertos
 var=Pierre : pasar variables
 -v : volumenes, mapear directorios
```

Supervisor Docker: Reinicia Procesos automáticamente, no mas restart manual


