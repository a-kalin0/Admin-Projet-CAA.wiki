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

- ping 

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114411228/052bac5c-5cc3-4391-8d47-67933a4e9ba1)

- dig 

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114411228/84257ea1-5f84-47a5-a624-4496db1a60d6)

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

### Reverse.lab

![image](https://user-images.githubusercontent.com/114411228/234322994-8d06e34b-9e0f-45ce-a56a-b114e816bc9e.png) 

### Lancement du conteneur

- CLIQUEZ [ICI](https://github.com/a-kalin0/Admin-Projet-CAA/wiki/USERS#lancement-du-conteneur)

### Test de fonctionnement

- ping 

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114411228/139e440f-d244-4974-98f2-38917e7f4a29)

- dig 

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114411228/fc5297f6-a803-4654-b146-7ccf3a68468d)

- dig -x 

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114411228/2901dca0-6dd7-420b-8a48-f80d0f4a9553)

## Maintenance DNS

- Ajout / Modification / Suppression d'un user DNS

   - Connectez-vous au serveur via SSH.
   - Accédez au répertoire contenant les fichiers de configuration DNS, dans /etc/bind.
   - Éditez le fichier de zone correspondant à votre domaine (par exemple, woodytoys.lab).
   - Ajoutez, modifiez ou supprimez des records DNS.
   - Enregistrez le fichier et redémarrez le service BIND (sudo systemctl restart bind9).

- Troubleshooting

   - Les logs de BIND se trouvent généralement dans /var/log/syslog ou /var/log/named.
   - Utilisez des commandes comme grep, tail, ou less pour consulter et rechercher des erreurs spécifiques dans les logs.
   - Si vous êtes sur docker desktop, les logs se trouvent dans un onglet dédié, vous pouvez voir les logs et les éventuelles erreurs pour chaque conteneurs 

- Mises à jour 

   - Connectez-vous au serveur via SSH.
   - Mettez à jour la liste des paquets disponibles : sudo apt-get update.
   - Mettez à jour BIND spécifiquement : sudo apt-get install --only-upgrade bind9.
   - Redémarrez le service BIND pour appliquer les changements : sudo systemctl restart bind9.service ou sudo service bind9 restart

- Erreurs fréquentes et solutions

1. Problèmes de syntaxes 

   - Regarder les logs 
   - Aller dans le fichier indiquant l'erreur et vérifier la syntaxe du fichier avec les commandes : named-checkconf ou named-checkzone
   - Sauvegarder le fichier et reessayer 

2. Problèmes de ping, de délégation ou de reverse
   
   - Vérifier les logs pour trouver les potentielles sources de problèmes
   - Vérifier le nommage des fichiers et des zones de délégation et reverse
   - Vérifier l'adressage IP des records 