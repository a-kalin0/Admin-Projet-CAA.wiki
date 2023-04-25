## Mail

### Dockerfile

==> Image 

==> Explication

### Dovecot

==> Image 

==> Explication

### Main.cf

==> Image 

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