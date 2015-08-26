Welcome to the MyDocker wiki!

Para drupal:

```
# Clonamos el siguiente repo
git clone git@github.com:docker-library/drupal.git
cd drupal/7

# Desde un entorno que entiende docker
docker run --name some-drupal -p 8080:80 -d drupal
```

