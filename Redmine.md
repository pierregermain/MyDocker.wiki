# Install Redmine using docker compose

Go to https://github.com/sameersbn/docker-redmine/

Execute:

```
   git clone git@github.com:sameersbn/docker-redmine.git
   cd docker-redmine/
   git fetch
   git branch
   git checkout 4.2-stable 
   git pull origin 4.2-stable 
   docker-compose up
```

Go to http://localhost:10083 , login with admin/admin and change your password. We will use for now admin/12345678