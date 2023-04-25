## Mail

### Dockerfile

![image](https://user-images.githubusercontent.com/114411228/234321705-89b7a234-4188-46ba-8df7-ea45dfb69a50.png) 

==> Explication

### Dovecot.conf

![image](https://user-images.githubusercontent.com/114411228/234321529-22442982-7c8d-4c78-80b9-00a3422d3bee.png)

==> Explication

### Main.cf

![image](https://user-images.githubusercontent.com/114411228/234321074-364a689b-234d-4073-b2ef-14aa1701b2c0.png)

==> Explication

### Lancement du conteneur

- CLIQUEZ [ICI](https://github.com/a-kalin0/Admin-Projet-CAA/wiki/USERS#lancement-du-conteneur)

### Test de fonctionnement

==> Commandes + images

- Dans le conteneur mail : 

   - Ajouter les users : adduser <user> + mot de passe <user> 

- Dans les 2 conteneurs employé :

   - Ajouter le user dédié : adduser <user> + mot de passe <user>

   ==> image

   - Ajouter les fichiers .muttrc : nano .muttrc 

   ==> image

   - Passer en mode super utilisateur : su <user>

   ==> image

   - Tester le mail : mutt  

   ==> images