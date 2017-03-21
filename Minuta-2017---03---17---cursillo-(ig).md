los contenedores se comunican por puertos

todo eso se hacia manualmente en docker

todo eso era muy complejo

# docker compose

solucionamos la complejidad

archivo jaml *(dockercompose.jml)*

comando :

```
docker-compose up
docker-compose stop
docker-compose start
docker-compose -d #demonio
docker-compose -s #levantados
```

en el root de drupal ya tenemos esos ficheritos


#composer

minimo php 5.5

en drupal 8 usa php 7

manejador dependencias php

php ha sido revolucionado por composer

## archivo phar

php composer.phar

meterlo en el /bin

### dependency injection

verlo mas adelante

### paquetes

#### doctrine

para acceder a la DB sin sentencias reales

#### forms

#### login


## autoload

vendor/package

---

basicamente te hace todas las dependencias

con composer puedes manejar d3ependencias por ambientes: quitar por ejemplo vistas UI en produccion

--- 

puedes configurar directorios

---

puedes hacer que ejecute ciertos scripts 

---

en el yaml tienes que decirle que version de paquetes usar

---

# Uso de Composer

Tu manejas tu composer principal
pero cada proyecto tiene su propio composer

composer.lock lleva todas las definiciones en tu proyecto ... es un array que te cagas ... ese fichero es bueno meterlo en git para saber que ha pasado.

no versionas /vendor etc.

## d8

minimo php 5.5.9

----

# Screencast

aacebedo/dnsdock


docker-compose.yml
 - services
   - www
   - db

docker-compose ps
docker ps
\
docker-compose exec bash