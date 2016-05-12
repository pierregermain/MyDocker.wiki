Contributing to the Drupal Console with docker from Igasi

#Install the Container

```
docker run --privileged=true -d -t -P -v ~/webapps/drupalconsole:/var/www/html:rw --name drupalconsole igasi/drupal8centos6base:latest
```
This will also run the container

#Running the container after installing

You only need this if you shutdown your container

```
docker start drupalconsole
```

#Connect to your container

To connect to your docker container

docker inspect drupalconsole | grep IPA

ssh root@dos.local
The password is root

#Installing Drupal Console

`composer install`
 - says that i should update first because of the lock file

`composer install`
 - says i am up to date

Then we do the following
 - Install like in the readme. TODO: Add Info
 - Insall like in the wiki. TOOD: Add Info
 - http://docs.drupalconsole.com/en/contributing/new-features.html

first we need to install Drupal

#Install Drupal 8

If you use Igasi's containers, you do no need password for the db

drupal site:install standard --langcode=en --db-type=mysql --db-host=127.0.0.1 --db-name=drupal --db-user=root --db-port=3306 --site-name="Drupal 8 Site Install" --site-mail=admin@example.com --account-name=admin --account-mail=admin@example.com --account-pass=admin -n

Once installed give permissions to your files directory

```
sudo chown -R apache:apache files/
```

Now we can acess our drupal site with admin/admin
