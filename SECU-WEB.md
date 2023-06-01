## SECU WEB

Bienvenue sur la documentation de l'implémentation de la sécurité liée au web.

***

### Prérequis 

- Avoir lu l'[analyse de sécurité](https://www.youtube.com/watch?v=dQw4w9WgXcQ) portant sur la sécurité web pour bien comprendre les risques dans ce domaine. 

***

### Implémentation du HTTPS

Pour implémenter le HTTPS, nous sommes parti sur Certbot pour obtenir le certificat SSL.

Dans un premier temps, on a rajouter dans notre Dockerfile une ligne en plus pour obtenir le certificat SSL par Certbot.
![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114412816/279df545-d2cf-4c3e-8818-feb96129f2e0)
 
De plus, il faut ajouter dans notre fichier de .conf un virtualHost pour le https

<IfModule mod_ssl.c>
  <VirtualHost *:443>
      ServerName www.l1-1.ephec-ti.be
      DocumentRoot /var/www/html/site_vitrine

      ErrorLog ${APACHE_LOG_DIR}/error.log
      CustomLog ${APACHE_LOG_DIR}/access.log combined
  </VirtualHost>
</IfModule>

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114412816/dd81fb7f-208b-46ed-a47e-74d0fbdf0ac4)




Bien reçu le certificat :
![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114412816/5bf67567-d084-47eb-a239-d52e6921db1a)

***

### Test de fonctionnement 

- www.l1-1.ephec-ti.be : nous pouvons voir sur les 2 captures d'écrans suivantes que le site s'affiche bien en https et que les certificats sont valides.

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114411228/41b2cae8-6963-4cd3-a5ca-105f375169b4)
![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114411228/725174dc-f1d2-4ca4-9513-d2b3cbaf4b7b)

- b2b.l1-1.ephec-ti.be : ici aussi, on peut constater que le site b2b s'affiche bien en https et que les certificats sont valides.

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114411228/0b9155d0-0637-4113-902e-7ca85c6c3a08)
![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114411228/a5925d4f-d7d9-432e-a157-a1027bc1e614)

