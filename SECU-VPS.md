## SECU VPS

La sécurité de notre infrastructure d'hébergement cloud est toute aussi importante que la sécurité de nos différents services. Voici donc une documentation sur la sécurisation de notre VPS.

***

### Prérequis 

- Avoir loué un VPS. 

***

- [Vidéo de Démonstration](https://ephec.sharepoint.com/sites/Rseaux_aide/Documents%20partages/General/Recordings/D%C3%A9mos-20230602_133149-Enregistrement%20de%20la%20r%C3%A9union.mp4?web=1)

***

### Mesures de sécurité existantes du VPS

Le VPS que nous avons loué est un VPS de chez OVH Cloud. Voici les [mesures de sécurité existantes](https://help.ovhcloud.com/csm/fr-vps-security-tips?id=kb_article_view&sysparm_article=KB0047708) pour notre VPS OVH CLOUD.

***

### Mesures de sécurité implémentées par nous 

Voici les mesures de sécurité que nous avons implémenté sur notre VPS OVH CLOUD : 

- [Mise à jour du système d'exploitation](https://help.ovhcloud.com/csm/fr-vps-security-tips?id=kb_article_view&sysparm_article=KB0047708#mettre-a-jour-votre-systeme-dexploitation)

   Basique mais toujours important de faire les dernières mis à jours contenant les derniers patchs de sécurité du vps.

   ![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114411228/5dc14554-a072-4171-8d38-bfe14cd892b5)
   ![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114411228/9e6d7667-86a0-4296-8c0c-e458120a87fc)
   

- [Installation de Fail2Ban](https://help.ovhcloud.com/csm/fr-vps-security-tips?id=kb_article_view&sysparm_article=KB0047708#installer-fail2ban) 

   Fail2ban est un framework de prévention contre les intrusions dont le but est de bloquer les adresses IP depuis lesquelles des pirates/malwares tentent de pénétrer dans votre système.
Ce paquet est recommandé, voire indispensable dans certains cas, pour protéger votre serveur des attaques de types Force Brute ou Déni de service.

   ![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114411228/18e946e9-afac-4eb9-92f5-0c930dd2f0a0)
 
   Après avoir installé et suivi les étapes dans la documentation d'OVH, on peut configurer comme on veut Fail2Ban.

- [Configuration du network firewall de notre VPS](https://help.ovhcloud.com/csm/fr-dedicated-servers-firewall-network?id=kb_article_view&sysparm_article=KB0043455)
   
   - Nous avons configuré un pare-feu pour spécifier les ports dont nous avions uniquement besoin dans le cadre du projet et ainsi éviter des attaques de DDos venant d'autres IPs. 

   ![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114411228/3c8ce66d-ab29-4c91-80b0-496ae8f382c7)

***

En conclusion, on peut implémenter énormément de mesures de sécurité sur un vps OVH CLOUD. C'est un argument qui renforce le sentiment que OVH est une valeur sure en termes de VPS.     
   