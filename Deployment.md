Deployment
==========

# Erstellung der Deploymentdateien

## Backend

```
$ git clone https://github.com/inventory-manager/inventory-manager.git
$ cd inventory-manager
$ export SYMFONY_ENV=prod
$ composer install --no-dev --optimize-autoloader
$ php bin/console cache:clear --env=prod --no-debug
```

## Frontend

```
$ git clone https://github.com/inventory-manager/im-polymer.git
§ cd im-polymer
$ npm install -g gulp bower && npm install && bower install
$ gulp serve:dist
(Ctrl+C)
```

# Deployment auf Production-Webserver

```

`` 

# Konfiguration des Webservers