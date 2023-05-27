## Web Publique

- Pour le web publique, nous avons du configurer du virtual hosting et donc les configurations ont du être adaptées. 

- Dockerfile : 

```
FROM php:7.4-apache

MAINTAINER 2TL1-1

RUN apt-get update && \
    apt-get install -y libzip-dev libicu-dev libonig-dev zlib1g-dev mariadb-client && \
    docker-php-ext-install mysqli pdo pdo_mysql && \
    docker-php-ext-enable mysqli && \
    a2enmod rewrite
RUN apt update -y
RUN apt install net-tools -y
RUN apt install nano -y
RUN apt install iputils-ping -y
RUN apt install traceroute -y
RUN apt install dnsutils -y
RUN apt install traceroute -y
RUN apt install links -y
RUN apt install tcpdump -y

COPY apache2.conf /etc/apache2/sites-available/apache2.conf
COPY b2b.conf /etc/apache2/sites-available/b2b.conf

RUN a2ensite apache2.conf
RUN a2ensite b2b.conf

COPY . /var/www/html
COPY ./site_vitrine /var/www/html/site_vitrine
COPY ./b2b /var/www/html/b2b
```

- b2b.conf

```
<VirtualHost *:80>
    ServerName b2b.l1-1.ephec-ti.be
    DocumentRoot /var/www/html/b2b

    ErrorLog ${APACHE_LOG_DIR}/b2b_error.log
    CustomLog ${APACHE_LOG_DIR}/b2b_access.log combined
</VirtualHost>
```

- apache2.conf 

```
<VirtualHost *:80>
    ServerName www.l1-1.ephec-ti.be
    DocumentRoot /var/www/html/site_vitrine

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

- Les fichiers site_vitrine et b2b sont littéralement le site affiché par le serveur web interne avec index.html pour le site_vitrine et index.php pour le site b2b.

### Lancement du conteneur 

Voir : [DOCKER-COMPOSE](https://github.com/a-kalin0/Admin-Projet-CAA/wiki/DOCKER-COMPOSE)