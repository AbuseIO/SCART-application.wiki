# Technical introduction

The AbuseIO Sexual Child Abuse Reporting Tool, for short SCART, is based on a [WinterCMS](https://wintercms.com/)environment. The WinterCMS environment is based on PHP and Laravel. 

_Note 19-8-2022: because of the E-mail secure verification proces build into SCART and the depends on SwiftMailer, WinterCMS version <= 1.1.9 must be used_

SCART can be installed as standalone application in an Ubuntu (linux) environment:
- nginx of apaache
- mariadb 
- php
- git 
- composer

_Note: it is also possible to install SCART in a docker environment; this is done by dockerizing nginx, mariadb and php with the source; is out of scope of this installation guide, contact if needed_

# Installation

1. VM environment with Ubuntu
2. Install WinterCMS with nginx (of apache), mariadb, php and composer
3. Add [WinterCMS builder plugin](https://github.com/wintercms/wn-builder-plugin) ; (root of wintercms) 
```
composer require --dev winter/wn-builder-plugin
```
4. Try to login into the backend; continue when working
5. Go to root of wintercms
6. Git clone AbuseIO/SCART-application scart
7. cd scart
8. run composer
```
composer self-update --1 && composer update
```
9. update wintercms 
```
php artisan winter:up
```
10. login into the backend and update configuration





