## Schéma Woodytoys

![image](https://user-images.githubusercontent.com/114411228/225030746-a57c550b-b834-4aa3-9a89-6dc01cb8470f.png)

### Explication et justification

- DMZ_1 : Serveurs mail, web et résolveur. Accessbiles depuis l'extérieur de l'entreprise.  
- DMZ_2 : DB. En dehors de la DMZ_1 pour des raisons de sécurité et ainsi éviter des attaques de type injection de requêtes.  
- Intranet : Serveurs web interne et SOA.  
- LAN : Réseau local avec 6 sous-réseaux (30 adresses ip disponibles dans chaque sous-réseau).  
- Firewalls :  
   * Le premier pour isoler Internet et la DMZ_1 et ainsi filtrer le trafic externe pour éviter des attaques par Internet.  
   * Le second pour isoler l'intranet et le LAN. Il permet aussi de protéger la DB. 


## Schéma Infra 

![image](https://user-images.githubusercontent.com/114411228/223449122-cded5786-c063-432c-a26a-9522748e7663.png)

### Explication et justification 

==> Même chose que le schéma Woodytoys mais version Cloud

==> A CORRIGER !!! PAS "serveurs" mais "conteneurs" 

- Auteurs des deux schémas : Arthur Kalinowska et Anthony Iv.