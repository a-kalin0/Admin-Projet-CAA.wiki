## Cloud

Pour le cloud, nous somme partis sur un VPS d'OVH CLOUD. Il nous permet d'héberger notre partie intranet et publique.

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114411228/1a3c6ee4-20be-48b3-a200-80331a255804)

***

### Connexion au VPS

Pour se connecter au VPS, il faut se connecter en SSH depuis un terminal en tapant cette commande : 

```
ssh ubuntu@193.70.112.34
<mot de passe>
```

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114411228/9ba4cab1-314d-4a0c-be72-87d152dab39b)

***

### Configuration des fichiers 

Pour la configuration des fichiers, nous avons repris les configurations des différents services internes avec un [docker-compose](https://github.com/a-kalin0/Admin-Projet-CAA/wiki/DOCKER-COMPOSE) pour économiser beaucoup de temps. Ensuite au niveau du VPS, il fonctionne un peu comme une machine virtuelle c'est à dire qu'une fois dedans il suffit juste d'installer docker engine, de faire les différentes configurations vues aux tps d'admin, d'installer git et de clôner sa repository.    

***

### Test de fonctionnement

On peut tester notre réseau au niveau de l'[intranet](https://github.com/a-kalin0/Admin-Projet-CAA/wiki/CLOUD#intranet) et de la [partie publique](https://github.com/a-kalin0/Admin-Projet-CAA/wiki/CLOUD#partie-publique). 

### Intranet

Le web et la base de données avec la commande : ```links "http://www.woodytoys.lab/index.php"```.

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114411228/a49618a2-f04b-47f9-8105-e48891cb1d5e)

Un ping vers une zone interne avec : ```ping www.woodytoys.lab```.

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114411228/5e20001d-4d22-4b00-b1a1-384d767c1baa)

Un dig de cette zone avec : ```dig @172.20.1.2 www.woodytoys.lab```.

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114411228/2c300dd7-79f9-4570-8095-03635e273900)

Un envoi de mail avec mutt.

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114411228/7003e810-6541-4c39-b6fa-c282647d6613)

### Partie Publique

- Test du [web publique](https://github.com/a-kalin0/Admin-Projet-CAA/wiki/WEB-PUBLIQUE#test-de-fonctionnement)

- Test du [mail publique](https://github.com/a-kalin0/Admin-Projet-CAA/wiki/MAIL-PUBLIQUE#test-de-fonctionnement) 

***

### Maintenance

Pour assurer une bonne maintenance du VPS, il est important de lire la [documentation officielle](https://help.ovhcloud.com/csm/fr-vps-getting-started?id=kb_article_view&sysparm_article=KB0047736) du site pour bien prendre en main le serveur.