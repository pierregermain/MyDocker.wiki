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

```
groups
sudo usermod -aG docker pierre
```

# Hola Mundo en Docker

```
sudo docker run hello-world
# repositorios instalados
sudo cat /var/lib/docker/repositories-aufs | python -m json.tool
```

# Uso de los contenedores de Igasi

## Organización de las partes del proyecto

Vamos a usar Rutas concretas donde usar nuestros proyectos. Un proyecto tendrá las siguientes tres carpetas:
 - db: Aqui descargaremos la DB del entorno dev
 - files: Aqui descargaremos los ficheros subidos a dev
 - drupal: Aqui clonaremos el código del proyecto que se encuentra en git

Por ejemplo si tengo un proyecto llamado nombreproyecto, podría tener una estructura muy parecida a la siguiente:

```
[nombreproyecto] tree -L 2
.
├── db
│   └── nombreproyecto.sql.gz
├── drupal
│   ├── authorize.php
│   ├── CHANGELOG.txt
│   ├── config.codekit
│   ├── COPYRIGHT.txt
│   ├── cron.php
│   ├── dronixbasics.make
│   ├── includes
│   ├── index.php
│   ├── INSTALL.mysql.txt
│   ├── INSTALL.pgsql.txt
│   ├── install.php
│   ├── INSTALL.sqlite.txt
│   ├── INSTALL.txt
│   ├── LICENSE.txt
│   ├── MAINTAINERS.txt
│   ├── misc
│   ├── modules
│   ├── profiles
│   ├── README.txt
│   ├── robots.txt
│   ├── scripts
│   ├── sites
│   ├── themes
│   ├── update.php
│   ├── UPGRADE.txt
│   ├── web.config
│   └── xmlrpc.php
└── files
    └── nombreproyecto.tar.gz
```

