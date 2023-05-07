## Resolver

### Dockerfile

![image](https://user-images.githubusercontent.com/114411228/234322496-ced121ea-87f9-4d94-ba50-2a9c413d9bbd.png)

Explication :

Ce Dockerfile utilise une image Ubuntu avec BIND9 préinstallé, installe plusieurs outils réseau et copie le fichier de configuration BIND9. Il expose également les ports 53/udp et 53/tcp et lance BIND9 avec la commande named -g lorsque le conteneur est démarré.

### Named.conf

![image](https://user-images.githubusercontent.com/114411228/234322662-bb7b0119-6913-4711-8781-1db414593bb5.png)

Explication :

La première partie "options" définit les options globales du serveur, comme le dossier de travail, les adresses IP autorisées à effectuer des requêtes, les adresses IP écoutées et le fichier PID utilisé pour le processus du serveur.

La deuxième partie "zone" définit les zones gérées par le serveur. Chaque zone est définie par son nom et son type, et contient des informations sur les enregistrements DNS pour cette zone. Ici, la zone "." est la zone racine du DNS et contient des informations sur les serveurs racines. La zone "localhost" contient des informations sur l'adresse IP locale, et la zone "woodytoys.lab" définit une zone locale avec un serveur DNS de redirection spécifié.

Chaque zone est ensuite suivie de son propre fichier de données DNS, qui contient les enregistrements DNS pour cette zone. Les fichiers de données spécifiés sont /etc/bind/db.local pour la zone "localhost", /etc/bind/db.127 pour la zone "127.in-addr.arpa" et les zones "woodytoys.lab" et "0.17.172.in-addr.arpa" utilisent les serveurs DNS de redirection spécifiés pour effectuer les résolutions DNS.

### Lancement du conteneur

- CLIQUEZ [ICI](https://github.com/a-kalin0/Admin-Projet-CAA/wiki/USERS#lancement-du-conteneur)

### Test de fonctionnement

==> Commandes + images

- ping 

- dig 

### Maintenance

## Soa

### Dockerfile

![image](https://user-images.githubusercontent.com/114412816/235518097-7b7f6eb1-c010-41d3-9172-55a1e4016857.png)

Explication :

Ce Dockerfile crée une image Docker à partir de l'image Ubuntu avec le serveur DNS Bind9 installé. Il installe également des outils de réseau, copie les fichiers de configuration pour Bind9 et expose les ports utilisés par le serveur. Enfin, la commande par défaut à exécuter lorsque le conteneur est démarré est le serveur Bind9 en mode daemon.

### Named.conf

![image](https://user-images.githubusercontent.com/114411228/234322876-de94c41d-583f-4581-bfa3-fb9f41e8b795.png)

Explication : 

La section "options" définit les options de configuration générales du serveur, telles que le répertoire de cache, les autorisations de requête, les autorisations de récursion et les adresses IP à écouter.

La section "zone" est utilisée pour définir les zones de recherche du serveur DNS. Ici, il y a une zone racine "." qui est utilisée pour la résolution de noms DNS, la zone "localhost" qui est utilisée pour la résolution des noms locaux, la zone "127.in-addr.arpa" qui est utilisée pour résoudre les adresses IP en noms de domaines, la zone "woodytoys.lab" qui est utilisée pour résoudre les noms de domaines de l'entreprise WoodyToys et enfin la zone "1.20.172.in-addr.arpa" qui est utilisée pour résoudre les adresses IP de l'entreprise WoodyToys en noms de domaines. Chaque zone spécifie également un fichier de zone correspondant pour stocker les enregistrements de ressources correspondants.

### Wooodytoys.lab

![image](https://user-images.githubusercontent.com/114411228/234323097-7e11b53f-9cff-444b-a9e6-368a7a8662cd.png)

==> Explication

### Reverse.lab

![image](https://user-images.githubusercontent.com/114411228/234322994-8d06e34b-9e0f-45ce-a56a-b114e816bc9e.png) 

==> Explication

### Lancement du conteneur

- CLIQUEZ [ICI](https://github.com/a-kalin0/Admin-Projet-CAA/wiki/USERS#lancement-du-conteneur)

### Test de fonctionnement

==> Commandes + images

- ping 

- dig 

- dig -x 

### Maintenance