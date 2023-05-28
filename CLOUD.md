## Cloud

Pour le cloud, nous somme partis sur un VPS d'OVH CLOUD. Il nous permet d'héberger notre partie intranet et publique.

==> Image du VPS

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

On peut tester notre réseaux : 

Le web et la base de données avec la commande : ```links "http://www.woodytoys.lab/index.php"```.

==> Image

Un ping vers une zone interne avec : ```ping www.woodytoys.lab```.

==> Image 

Un dig de cette zone avec : ```dig @172.20.1.2 www.woodytoys.lab```.

==> Image

Un envoi de mail avec mutt.

==> Image

***

### Maintenance

Pour la maintenance et le troubleshooting, il faut regarder les journaux et logs de la VM AZURE.