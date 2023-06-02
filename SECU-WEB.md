## SECU WEB

Bienvenue sur la documentation de l'implémentation de la sécurité liée au web.

***

### Prérequis 

- Avoir lu l'[analyse de sécurité](https://www.youtube.com/watch?v=dQw4w9WgXcQ) portant sur la sécurité web pour bien comprendre les risques dans ce domaine. 

***

- [Vidéo de Démonstration](https://ephec.sharepoint.com/sites/Rseaux_aide/Documents%20partages/General/Recordings/D%C3%A9mos-20230602_141254-Enregistrement%20de%20la%20r%C3%A9union.mp4?web=1)

***

### Implémentation du HTTPS

Pour mettre en place le HTTPS, nous avons opté pour Certbot afin d'obtenir le certificat SSL.

Dans un premier temps, nous avons ajouté une ligne supplémentaire dans notre Dockerfile pour obtenir le certificat SSL.

```
RUN apt-get install -y certbot python3-certbot-apache
```

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114412816/279df545-d2cf-4c3e-8818-feb96129f2e0)
 
De plus, pour que le https fonctionne il ne faut pas oublier d'ajouter un VirtualHost *:443 dans le fichier .conf 

```
<IfModule mod_ssl.c>
  <VirtualHost *:443>
      ServerName www.l1-1.ephec-ti.be
      DocumentRoot /var/www/html/site_vitrine

      ErrorLog ${APACHE_LOG_DIR}/error.log
      CustomLog ${APACHE_LOG_DIR}/access.log combined
  </VirtualHost>
</IfModule>
```

Voici à quoi ressemble notre fichier .conf en ajoutant le VirtualHost pour le https

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114412816/dd81fb7f-208b-46ed-a47e-74d0fbdf0ac4)

Cependant, malgré les modifications apportées, nous n'avons pas réussi à obtenir le site en HTTPS.

La solution que nous avons trouvée consistait à exécuter ces commandes dans l'ordre directement dans le conteneur "web_public" :

```
apt update
apt install python3 python3-venv libaugeas0 -y
apt-get remove certbot
python3 -m venv /opt/certbot/
source /opt/certbot/bin/activate
pip install --upgrade pip
pip install certbot certbot-apache
ln -s /opt/certbot/bin/certbot /usr/bin/certbot
certbot --apache
```
Après avoir exécuté ces commandes, nous avons réussi à obtenir le certificat SSL, comme le montre la capture d'écran ci-dessous.

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114412816/5bf67567-d084-47eb-a239-d52e6921db1a)

***

### Test de fonctionnement 

- www.l1-1.ephec-ti.be : nous pouvons voir sur les 2 captures d'écrans suivantes que le site s'affiche bien en https et que les certificats sont valides.

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114411228/41b2cae8-6963-4cd3-a5ca-105f375169b4)

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114411228/725174dc-f1d2-4ca4-9513-d2b3cbaf4b7b)

- b2b.l1-1.ephec-ti.be : ici aussi, on peut constater que le site b2b s'affiche bien en https et que les certificats sont valides.

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114411228/0b9155d0-0637-4113-902e-7ca85c6c3a08)

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114411228/a5925d4f-d7d9-432e-a157-a1027bc1e614)

