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
$ cd im-polymer
$ npm install -g gulp bower && npm install && bower install
$ gulp serve:dist
(Ctrl+C)
```

# Deployment auf Production-Webserver

```
$ cp /pfad/zum/backend /pfad/zum/documentroot/
$ cp /pfad/zum/fronted/dist /pfad/zum/documentroot/web
```

# Konfiguration des Webservers

## NGINX

http://symfony.com/doc/current/cookbook/configuration/web_server_configuration.html#nginx

## Apache

http://symfony.com/doc/current/cookbook/configuration/web_server_configuration.html#apache-with-mod-php-php-cgi

# Quellen
- http://symfony.com/doc/current/cookbook/deployment/tools.html
- https://github.com/PolymerElements/polymer-starter-kit#development-workflow
- http://symfony.com/doc/current/cookbook/configuration/web_server_configuration.html