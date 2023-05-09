## Web

### Dockerfile

![image](https://user-images.githubusercontent.com/114412816/234321702-75817eb2-6c57-465a-a8a2-5292b8cf3d91.png)

Explication :

Ce Dockerfile crée une image Docker contenant une installation de PHP 8.0 avec Apache, qui sert une page web à partir du fichier "index.php". L'image expose le port 80 et est configurée pour exécuter Apache en mode "foreground" lorsqu'elle est utilisée pour lancer un conteneur Docker.

### Apache2

![image](https://user-images.githubusercontent.com/114412816/234322124-31264645-7ed3-4d93-a8ae-b236eb97b4d4.png)

Explication :

Notre fichier "apache2.conf" est utilisé pour configurer le serveur Apache en spécifiant le port d'écoute, le nom de domaine, les fichiers de configuration des modules, les emplacements des fichiers journaux d'erreur et d'accès, et le niveau de verbosité des messages dans le fichier journal d'erreur.

### Index.php

![image](https://user-images.githubusercontent.com/114412816/234321972-442888b9-8182-4b26-b10f-b629e4669bc8.png)

Explication : 

La première ligne "<?php echo 'Bienvenue sur le site de Woodytoys !'; ?>" affiche le message de bienvenue sur la page d'accueil du site.

Ensuite, le script PHP établit une connexion à la base de données MySQL en utilisant les informations d'identification de connexion.

Après avoir établi la connexion, le script exécute une requête SQL pour récupérer toutes les données de la table "inventory". Ensuite, il parcourt les résultats de la requête et les affiche dans un tableau HTML en utilisant une boucle while. Chaque ligne du tableau correspond à une entrée dans la table "inventory", et chaque colonne représente un champ dans la table.

Si la requête ne retourne aucun résultat, le script affiche un message indiquant qu'aucun résultat n'a été trouvé.

Enfin, le script ferme la connexion à la base de données.

### Lancement du conteneur

- CLIQUEZ [ICI](https://github.com/a-kalin0/Admin-Projet-CAA/wiki/USERS#lancement-du-conteneur)

### Test de fonctionnement

- Links http://www.woodytoys.lab/index.php

![image](https://user-images.githubusercontent.com/114412816/234323313-4afae500-c452-42b4-ba77-6cd0ce224016.png)

## DB

### Dockerfile

![image](https://user-images.githubusercontent.com/114412816/234323619-0ca249f2-1658-4efc-8dae-664a791d9827.png)

Explication : 

ce Dockerfile crée une image Docker de la base de données MySQL, crée une base de données vide et charge un script SQL au démarrage pour la remplir avec des données initiales.

### Test.sql

![image](https://user-images.githubusercontent.com/114412816/234324142-19d8797f-5049-401a-9038-741451866c8c.png)

Explication : 

Ce fichier .sql nous permet de tester le service web en créant une base de données. Si le service web fonctionne on devrait retrouvé les données qu'on a insérer dans notre table sur la page 'http://www.woodytoys.lab/index.php'

### Lancement du conteneur

- CLIQUEZ [ICI](https://github.com/a-kalin0/Admin-Projet-CAA/wiki/USERS#lancement-du-conteneur)

### Test de fonctionnement

- Mysql -uroot -p / Mysql -u <user>

![image](https://user-images.githubusercontent.com/114412816/234325904-675d66ad-2457-40dc-897a-43e0b6db0805.png)

- Show databases; 

![image](https://user-images.githubusercontent.com/114412816/234325984-215bb335-0cb8-4d31-9ec5-1a154d93400e.png)

- Use <database>;

![image](https://user-images.githubusercontent.com/114412816/234326434-92231557-d5ec-4bcd-9eaf-0ee4bb5e63cf.png)

- SELECT * FROM <table>;

![image](https://user-images.githubusercontent.com/114412816/234326510-f4105072-6d8a-44ce-b736-5d2d06998497.png)

## Maintenance WEB

- Ajout / Modification / Suppression d'un site web

   - Créer un fichier HTML ou PHP, modifier ou supprimer le fichier actuellement utilisé 
   - Modifier le Dockerfile en fonction des modifications, notamment les liens vers les fichiers 

- Troubleshooting

Les logs de apache se trouvent généralement dans /var/log/apache2/access.log.
Utilisez des commandes comme grep, tail, ou less pour consulter et rechercher des erreurs spécifiques dans les logs.
Si vous êtes sur docker desktop, les logs se trouvent dans un onglet dédié, vous pouvez voir les logs et les éventuelles erreurs pour chaque conteneurs

- Mises à jour

   - Connectez-vous au serveur via SSH.
   - Mettez à jour la liste des paquets disponibles : sudo apt-get update.
   - Mettez à jour Apache2 spécifiquement : sudo apt-get install --only-upgrade apache2.
   - Redémarrez le service Apache pour appliquer les changements : sudo systemctl restart apache2.service ou sudo service apache2 restart

- Erreurs fréquentes et solutions

1. Problèmes d'affichage du site ou de la DB

- Analyser l'erreur et aller vérifier dans les logs 
- Vérifier les liens de fichiers, les noms de fichiers, l'adressage IP et si les fichiers sont correctement écrits