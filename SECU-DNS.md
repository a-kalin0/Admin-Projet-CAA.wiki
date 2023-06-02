## SECU DNS

Bienvenue sur la documentation de l'implémentation de la sécurité DNS.

***

### Prérequis 

- Avoir lu l'[analyse de sécurité](https://github.com/a-kalin0/Admin-Projet-CAA/wiki/Analyse-de-sécurité-DNS) portant sur la sécurité DNS pour bien comprendre les risques dans ce domaine. 

***

- [Vidéo de Démonstration](https://ephec.sharepoint.com/sites/Rseaux_aide/Documents%20partages/General/Recordings/D%C3%A9mos-20230602_140425-Enregistrement%20de%20la%20r%C3%A9union.mp4?web=1)

***

### Implémentation du DNSSEC

- Voici le [tuto](https://www.digitalocean.com/community/tutorials/how-to-setup-dnssec-on-an-authoritative-bind-dns-server-2#dnssec-master-configuration) qui a été suivi pour implémenter le DNSSEC.

Pour générer les clés, nous avons commencé par modifier notre Dockerfile du DNS public en y ajoutant ces 3 commandes.
```
RUN cd /etc/bind
RUN dnssec-keygen -a RSASHA256 -b 1024 -n ZONE l1-1.ephec-ti.be
RUN dnssec-keygen -a RSASHA256 -b 1024 -n ZONE -f KSK l1-1.ephec-ti.be
```
![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114412816/8b165662-54a3-46ae-9c59-75350c5948a8)

Cependant, lors du lancement de nos conteneurs, nous avons remarqué que les clés n'étaient pas placées au bon endroit (dans /etc/bind), mais plutôt à la racine. 
Par conséquent, nous avons dû les créer directement dans le conteneur du DNS public.

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114412816/c24a17d9-577c-44fb-8ade-d5cafb5c4db5)

Une fois que les clés sont correctement placées, nous pouvons exécuter les commandes suivantes dans l'ordre :
```
cat Kl1-1.ephec-ti.be.+008+*.key >> l1-1.ephec-ti.be
dnssec-signzone -t -g -o l1-1.ephec-ti.be l1-1.ephec-ti.be /etc/bind/Kl1-1.ephec-ti.be.+008+*.private
dig DNSKEY l1-1.ephec-ti.be @172.20.1.9 +multiline
service named restart 
cat dsset-l1-1.ephec-ti.be.
``` 

Sur ce screen en dessous, on peut clairement voir que la zone a été signée.

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114412816/f86c9c6e-e710-4109-b353-3f178b0b792d)

***

### Test de fonctionnement 

Nous pouvons vérifier si notre DNSSec a été correctement mis en place en utilisant MXToolBox, par exemple

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114412816/23ffcada-3ee3-4b0a-aaea-42e235c8c343)
