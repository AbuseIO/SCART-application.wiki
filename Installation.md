# Technical introduction

The AbuseIO Sexual Child Abuse Reporting Tool, for short SCART, is based on a [WinterCMS](https://wintercms.com/)environment. The WinterCMS environment is based on PHP and Laravel. 

SCART can be installed as standalone application in an Ubuntu (linux) environment:
- nginx of apaache
- mariadb 
- php
- git 
- composer

_Note: it is also possible to install SCART in a docker environment; this is done by dockerizing nginx, mariadb and php with the source; is out of scope of this installation guide, contact if needed_

# Installation

1. Ubuntu 2.22 LTS or other stable version
2. Install WinterCMS with nginx, mariadb, php and composer
3. Add [WinterCMS builder plugin](https://github.com/wintercms/wn-builder-plugin) ; (root of wintercms) 
```
composer require --dev winter/wn-builder-plugin
```
4. Try to login into the backend; continue when working
5. Go to plugins directory of the wintercms installation
6. Git clone AbuseIO/SCART-application scart
7. Go to the root of the wintercms installation
8. run composer
```
composer self-update --1 && composer update
```
9. update wintercms 
```
php artisan winter:up
```
10. login into the backend and config SCART




