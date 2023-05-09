## Mail

### Dockerfile

![image](https://user-images.githubusercontent.com/114411228/234321705-89b7a234-4188-46ba-8df7-ea45dfb69a50.png) 

Explication : 

Ce Dockerfile créer une image basée sur la dernière version d'Ubuntu. 

Le mainteneur de cette image est identifié comme étant le groupe 2TL1.

Ensuite, il y a plusieurs commandes RUN qui sont exécutées pour installer les services de messagerie Dovecot et Postfix sur l'image Ubuntu.

Les fichiers de configuration dovecot.conf et main.cf sont ensuite copiés depuis le répertoire local vers le répertoire correspondant dans l'image.

La commande EXPOSE est utilisée pour spécifier les ports qui doivent être exposés pour que les conteneurs puissent y accéder depuis l'extérieur. Dans notre cas, les ports 25, 143 et 110 sont exposés pour la communication SMTP, IMAP et POP3, respectivement.

Enfin, la commande CMD spécifie les commandes à exécuter lorsque le conteneur est lancé. Dans notre cas, le service Postfix et le service Dovecot sont démarrés, puis la commande tail -f /dev/null est exécutée pour maintenir le conteneur en cours d'exécution sans rien faire.

### Dovecot.conf

![image](https://user-images.githubusercontent.com/114411228/234321529-22442982-7c8d-4c78-80b9-00a3422d3bee.png)

Explication :

* Les protocoles POP3 et IMAP sont activés.
* Les utilisateurs sont stockés dans la base de données des mots de passe système (shadow) et dans la base de données des utilisateurs système (passwd).
* Dovecot doit appartenir au groupe "mail" pour avoir les autorisations nécessaires sur le dossier de stockage de courrier.
* La localisation du courrier est définie comme mbox (format de stockage de courrier UNIX) dans le dossier de messagerie de l'utilisateur (~ / mail) et la boîte de réception est stockée dans /var/mail/%u.
* Le SSL est désactivé pour faciliter le TP.
* La journalisation est activée avec un niveau de détail élevé pour les authentifications et les messages d'erreur.

### Main.cf

![image](https://user-images.githubusercontent.com/114411228/234321074-364a689b-234d-4073-b2ef-14aa1701b2c0.png)

Explication : 

Il définit les paramètres du serveur de messagerie tels que son identité, son domaine, les domaines acceptant le courrier électronique, les réseaux autorisés à envoyer du courrier électronique via le serveur SMTP, les restrictions d'accès pour les relais SMTP, etc.

### Lancement du conteneur

- CLIQUEZ [ICI](https://github.com/a-kalin0/Admin-Projet-CAA/wiki/USERS#lancement-du-conteneur)

### Test de fonctionnement

==> Commandes + images

- Dans le conteneur mail : 

   - Ajouter les users : adduser <user> + mot de passe <user> 

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114412816/7d7a2e2e-e4e6-4f9b-86a6-c792cd28de3a)


- Dans les 2 conteneurs employé :

   - Ajouter le user dédié : adduser <user> + mot de passe <user>

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114412816/6b2a69a4-23e1-46bc-a95b-d652d947ad2c)
![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114412816/28214d7a-f402-41f3-9c65-6db99758c868)

   - Ajouter les fichiers dans /home/<user> .muttrc : nano .muttrc 

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114412816/4e0a82fc-32de-430c-a167-6bffbec54a2f)
![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114412816/3588bfe7-b4f4-4151-9a2a-b946d9562bfe)

   - Passer en mode super utilisateur : su <user>

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114412816/f825de67-1bb8-4586-8219-f70f676249de)

   - Tester le mail : mutt  

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114412816/ab2a82a7-8aec-448e-b6b8-657e7d54ea26)

## Maintenance MAIL

- Ajout / Modification / Suppression d'un utilisateur mail 

   - Dans le conteneur de l'utilisateur ==> adduser "nom" et suivre les étapes + ajouter le fichier .muttrc (le créer de préférence avant pour gagner du temps)
   - Dans le conteneur mail ==> ajouter les users avec les mêmes paramètres et ceux des conteneurs users

- Troubleshooting

Si vous êtes sur docker desktop, les logs se trouvent dans un onglet dédié, vous pouvez voir les logs et les éventuelles erreurs pour chaque conteneurs

- Mises à jour

   - Connectez-vous au serveur via SSH.
   - Mettez à jour la liste des paquets disponibles : sudo apt-get update.
   - Mettez à jour les services qui peuvent être mis à jour : sudo apt list --upgradable.
   - Mettez à jour un service spécifiquement : sudo apt-get install --only-upgrade "service". Ici postfix ou dovecot.

- Erreurs fréquentes et solutions

1. Problèmes d'envoi de mail ou de connexion à la boite mail 

- Bien vérifier si les users sont ajoutés et si les fichiers .muttrc sont bien configurés
- Analyser les logs du conteneurs mail 
- Vérifier les liens de fichiers, les noms de fichiers, l'adressage IP et si les fichiers sont correctement écrits