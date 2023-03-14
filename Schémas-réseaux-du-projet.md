## Schéma Woodytoys

![image](https://user-images.githubusercontent.com/114412816/225108968-239bcb47-741a-4e4e-ba0f-c0aca51fefc2.png)

* Auteurs : Arthur Kalinowska et Anthony Iv  

### Explication et justification

Pour le schéma réseau de Woodytoys, nous sommes partis sur les choix suivants :  

- DMZ_1 : Cette zone contient les serveurs mail, web et le résolveur. Elle est accessible depuis l'extérieur de l'entreprise étant donné que c'est une zone publique.  
- DMZ_2 : Cette zone contient la base de données de l'entreprise Woodytoys. Elle est située en dehors de la DMZ_1 pour des raisons de sécurité et pour ainsi éviter des attaques de type injection de requêtes qui pourraient permettre à des personnes malveillantes de récupérer des données sensibles sur les clients de Woodytoys.  
- Intranet : Cette zone contient le serveur web interne et le SOA. Une autre raison du fait qu'on a pas mit la base de données dans la zone intranet et que si la basse de données crash cela affectera pas les autres serveurs.
- LAN : C'est un réseau local composé de 6 sous-réseaux (30 adresses ip disponibles dans chaque sous-réseau).  
- Firewalls :  
   * Le premier pare-feu sert à isoler Internet et la DMZ_1 et ainsi filtrer le trafic externe pour éviter des attaques par Internet.  
   * Le second pare-feu permet d'isoler l'intranet et le LAN. Il permet aussi de protéger la DB. C'est un ajout de sécurité non négligeable.


## Schéma Infra 

MISE A JOUR A VENIR

![image](https://user-images.githubusercontent.com/114411228/223449122-cded5786-c063-432c-a26a-9522748e7663.png)

### Explication et justification 

==> Même chose que le schéma Woodytoys mais version Cloud

==> A CORRIGER !!! PAS "serveurs" mais "conteneurs" 

- Auteurs des deux schémas : Arthur Kalinowska et Anthony Iv.