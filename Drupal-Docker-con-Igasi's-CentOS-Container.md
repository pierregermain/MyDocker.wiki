[Igasi](https://github.com/igasi/ansible_centos_drupal8) ha creado unos contenedores basados en CentOS para ejecutar Drupal. La idea es usar esto para ejecutar Drupal en tu máquina local usando un entorno de desarollo de pantheon en dev.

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

Una vez instalado Docker recomiendo habilitar el grupo Docker en nuestra distribución:
https://docs.docker.com/installation/ubuntulinux/#create-a-docker-group

```
groups
sudo usermod -aG docker nombre_usuario_a_agregar_al_grupo_docker
```

# Hola Mundo en Docker

```
sudo docker run hello-world
# repositorios instalados
sudo cat /var/lib/docker/repositories-aufs | python -m json.tool
```

# Uso de los contenedores de Igasi

## Organización de las partes del proyecto

Vamos a imaginarnos que tenemos nuestro proyecto en la ruta `~/nombreproyecto`

Vamos a usar Rutas concretas internas dentro de nuestro proyectos. Cada proyecto tendrá las siguientes tres carpetas:
 - *db*: Aquí descargaremos la DB del entorno dev
 - *files*: Aquí descargaremos los ficheros subidos a dev
 - *drupal*: Aquí clonaremos el código del proyecto que se encuentra en git

Se ha optado por esta organización en 3 partes ya que es la usada en en entorno de desarollo de pantheon.

Por ejemplo si tengo un proyecto llamado nombreproyecto, podría tener una estructura tal que así:

```
[nombreproyecto] tree -L 2
.
├── db
│   └── nombreproyecto.sql.gz
├── drupal
│   ├── (ficheros de drupal)
└── files
    └── nombreproyecto.tar.gz
```

## Descarga del Contenedor adecuado

Desde docker hub elegimos el contenedor que más se ajuste a nuestras necesidades:
https://hub.docker.com/r/igasi/

#### Para Drupal 7  entonces ejecutamos:
```
docker pull igasi/drupal7centosbase
```

#### Para Drupal 8
```
docker pull igasi/drupal8centos6base/
```

## Ejecución del Contenedor

#### Para Drupal 7
```
docker run --privileged=true -d -t -P -v ~/webapps/nombreproyecto:/var/www/html:rw --name nombreproyecto igasi/drupal7centosbase:latest
```

#### Para Drupal 8

```
docker run --privileged=true -d -t -P -v ~/webapps/nombreproyecto:/var/www/html:rw --name nombreproyecto igasi/drupal8centos6base:latest
```

Si queremos antes de ejecutar el contenedor matarlo usar lo siguiente:

```
docker stop nombreproyecto
docker rm -f nombreproyecto
```

### Averiguar la IP del Contenedor

```
docker inspect nombreproyecto|grep IPA
```

Imaginémonos que nos devuelve la IP 172.17.0.1

#### Configuración de Hosts en local

Si nuestro contenedor tiene la IP 172.17.0.1 podremos acceder a dicha IP con el dominio nombreproyecto.local si lo añadimos a nuestro fichero */etc/hosts* con la siguiente sintaxis

```
172.17.0.1 nombreproyecto.local
```
Así será más fácil conectarse al contenedor

Nota: Cada vez que levantes docker la IP puede cambiar. Tengo unos scripts en mi repo llamado *DevOps* para cambiar dicha IP de forma automática.

### Conectarse al contenedor

El usuario y la contraseña es *root*

```
ssh root@miproyecto.local
```

--------

#### En OS X

Hay un detalle con las IPs y los puertos en OS X. Primero debemos entender que el `DOCKER_HOST` address en Mac no puede ser localhost, porque estamos utilizando una VM con docker-machine o boot2docker. Por lo tanto primero debemos obtener el mapeo de puertos:
```
docker port <container name/id>
```
Debemos obtener algo similar a esto:
```
➜  files  docker port abcdocker
22/tcp -> 0.0.0.0:32769
80/tcp -> 0.0.0.0:32768
```
Esto significa que el puerto `80` para web está en el `32768` el problema es que nosotros no podemos acceder a localhost (`0.0.0.0`). Pero podemos obtener la IP del docker-machine con:
```
docker-machine ip <docker machine name>
```
En mi caso es la 192.168.99.100. Entonces, en mi caso para encontrar Apache, tengo que ir a http://192.168.99.100:32768/ y para accesar por ssh tengo que usar:

```
ssh -p 32769 root@192.168.99.100
```

Otra alternativa para entrar es con:
```
docker exec -it <container id> /bin/bash
```

Puedes encontrar el container id con `docker ps`

------

## Desde dentro del Contenedor:
Se han creado varios aliases interesantes. Para verlos ejecutar `alias`

### Levantar servicios

```
service httpd start && service mysqld start
```

### Instalación de la DB

Parámetros por defecto usado:
  - Nombre DB: *drupal*
  - Usuario DB: *root*
  - Contraseña: No hay contraseña
  - Puerto: No se usa puerto

para cambiar la contraseña desde mysql `SET PASSWORD FOR 'root'@'localhost' = PASSWORD('nuevaContraseña');`
#### Configuración de la DB

```
vi /var/www/html/drupal/sites/default/settings.php +215
```

#### Instalación de la DB
```
pv /var/www/html/db/nombreproyecto_database.sql.gz |gunzip|mysql -u root -p drupal
```

Nota: el comando *pv* sirve para controlar el tiempo transcurrido y los errores al usar tuberías *|*. Hay que instalarlo con yum.



### Instalación de los ficheros de la carpeta *sites/default/files*

```
tar -zvxf /var/www/html/files/nombreproyecto_files.tar.gz
mv /var/www/html/files/files_dev /var/www/html/drupal/sites/default/files
chown apache:root -R /var/www/html/drupal/sites/default/files
chmod g+w /var/www/html/drupal/sites/default/files
chown root:apache /var/www/html/drupal/sites/default/settings.php
drush cc all
```




# Dia a Dia con Docker

```
docker info
docker ps
docker inspect $DockerProject | grep IPA'
vim /etc/hosts
ssh root@nombreproyecto.local
```

Si no hay ningún contenedor corriendo

```
docker ps -a
docker start nombre-del-contenedor
```