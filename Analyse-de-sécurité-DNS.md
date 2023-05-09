## Identification des biens à protéger [1][3]
- Les serveurs DNS : résolveur et soa
- L'authenticité des employés qui accèdent au serveur DNS
- Les noms de domaine DNS
- Les registres et registars 
- Les fichiers de zone des domaines DNS
- Les logs des différents services
- La réputation de l'entreprise Woodytoys 

## Identification des vulnérabilités et des menaces qui en découlent [1][7][8]

De manière générale, le DNS fonctionne sans système d'authentification et de chiffrement. Il répond donc à toutes les requêtes, quel que soit le client. C'est pour cette raison qu'il y a beaucoup de moyens d'usurpation, de falsification et de manipulation pour tromper n'importe qui quant au système sur lequel la résolution DNS intervient réellement.

Les vulnérabilités du DNS peuvent se baser sur les normes de sécurité des systèmes d'information (C.A.I.D) : [11]

- Confidentialité : seules les personnes autorisées peuvent avoir accès aux informations qui leur sont destinées (notions de droits ou permissions). Tout accès indésirable doit être empêché.

- Authenticité : les utilisateurs doivent prouver leur identité par l'usage de code d'accès.

- Intégrité : les données doivent être celles que l'on attend, et ne doivent pas être altérées de façon fortuite, illicite ou malveillante. En clair, les éléments considérés doivent être exacts et complets.

- Disponibilité : l'accès aux ressources du système d'information doit être permanent et sans faille durant les plages d'utilisation prévues. Les services et ressources sont accessibles rapidement et régulièrement.

On pourrait classer les menaces selon plusieurs critères : 

- Problèmes de gestion : 
   - Mauvaise gestion des noms de domaine : Expiration de noms de domaine dues à une mauvaise gestion de ceux-ci.
   - Mauvaise gestion des certificats numériques : Expiration de noms de domaine dues à une mauvaise gestion de ceux-ci.

- Usurpation d'identité : 
   - ID Spoofing : Technique consistant à injecter de fausses données dans une communication en se faisant passer pour l'émetteur.
   - Cache Poisoning : Technique consistant à injecter de fausses informations dans un résolveur pour le corrompre.

- Déni de service 
   - Déni de service (Dos ou DDoS) : Technique consistant à rendre un service indisponible en le bombardant de requêtes.
   
- Tunneling DNS  
   - Tunneling DNS : Technique consistant à transformer le DNS ou système de noms de domaine en une arme de piratage.

- Autres  
   - Attaques zero-day : Logiciel malveillant exploitant les failles d'un logiciel pour lancer une cyberattaque.
   - Malwares : Virus, vers, cheveaux de Troie, ransomwares, spywares... Tout type de logiciel malveillant 
   - Piratage DNS : Technique impliquant des modifications non autorisées d'un résolveur hébergeant un domaine.
   - Shadowing DNS : Technique impliquant des modifications non autorisées au niveau des fichiers de zone d'un domaine.

## Identification des risques associés à chaque menace

- Mauvaise gestion des noms de domaine : 
   - Vols de noms de domaine
   - Redirections malveillantes vers des sites pas nets
   - Diminution de confiance de la part des clients
   - Perte de notoriété de l'entreprise
- Mauvaise gestion des certificats numériques : 
   - Attaques de phishing 
   - Interceptions de communications sensibles
   - Compromissions de la confidentialité des données
   - Usurpation d'identité
- ID Spoofing : 
   - Usurpation d'identité
   - Vol de données sensibles (mots de passe, données bancaires, ...)
   - Activités malveillantes sous une fausse identité
- Cache Poisoning : 
   - Falsification de données mise en cache sur le résolveur
   - Diffusion de fausses informations
   - Propagation de logiciels malveillants 
   - Exploitation de vulnérabilités
- Déni de service (DDoS) : 
   - Interruptions de services
   - Pertes de productivité et d'argents
   - Atteinte à la réputation de l'entreprise
   - Diversion pour d'autres attaques malveillantes
- Tunneling DNS : 
   - Contournement de Firewall ou autres mécanismes de sécurité
- Attaques zero-day : 
   - Compromission du système
   - Accès non autorisé à des informations sensibles
   - Propagation de logiciels malveillants
- Malwares : 
   - Pertes de données 
   - Vol d'informations sensibles et/ou personnelles
   - Espionnage 
   - Contrôle distant de système compromis 
   - Perturbation d'un réseau
- Piratage DNS : 
   - Redirection de trafic vers des sites web malveillants
   - Falsification de données DNS
   - Suppression de la résolution DNS pour des domaines ciblés
- Shadowing DNS : 
   - Falsification des record DNS
   - Redirection du trafic vers des serveurs malveillants
   - Attaques de phishing interceptions de données
   - Manipulations de communications

## Classification des menaces en fonction des risques

| Menace | Probabilité | Impact | Estimation du risque | Contre-mesure |
|--------|-------------|--------|----------------------|---------------|
| ID SPOOFING | Moyenne | Moyen | Modéré | Utiliser l'authentification à plusieurs facteurs (MFA) et des mécanismes de validation d'identité solides.|
| CACHE POISONING | Faible | Élevé | Modéré | Mettre en place des contrôles de sécurité pour surveiller et prévenir les attaques de cache poisoning.|
| MAUVAISE GESTION DES NOMS DE DOMAINES | Faible | Moyen | Bas | Suivre les bonnes pratiques de gestion des noms de domaine et effectuer des audits réguliers. |
| MAUVAISE GESTION DES CERTIFICATS NUMÉRIQUES | Faible | Moyen | Bas | Mettre en place un processus de gestion des certificats et des mécanismes de surveillance pour éviter les certificats non valides ou expirés. |
| PIRATAGE DNS | Moyenne | Élevé | Élevé | Utiliser le protocole DNSSEC pour garantir l'authenticité et l'intégrité des records DNS.                                                                  |
| SHADOWING DNS | Faible | Moyen | Bas | Effectuer des analyses régulières pour détecter les activités suspectes et mettre en place des mécanismes de détection des attaques de shadowing DNS. |
| DÉNI DE SERVICE (DDOS) | Élevée | Élevé  | Très élevé | Utiliser des solutions de mitigation des attaques DDoS, telles que des pare-feu, des filtres de trafic et des services de CDN. |
| ATTAQUES ZERO-DAY | Faible | Élevé  | Modéré | Mettre à jour régulièrement les logiciels et les systèmes d'exploitation pour appliquer les correctifs de sécurité et utiliser des solutions de détection d'intrusion. |
| MALWARES | Moyenne | Élevé | Élevé | Utiliser des logiciels antivirus et anti-malwares à jour, ainsi que des politiques de sécurité strictes pour limiter l'exposition aux malwares.|
| TUNNELING DNS | Faible | Moyen | Bas | Mettre en place des mécanismes de détection et de blocage des tunnels DNS non autorisés. |

## Contres mesures pour les risques identifiés

1. Authentification à plusieurs facteurs (MFA) 

- Risques contrés : 

- Explication : 

2. Mise en place de contrôles de sécurité pour surveiller et prévenir les attaques de cache poisoning

- Risques contrés : 

- Explication : 

3. Suivi des bonnes pratiques de gestion des noms de domaine et audits réguliers

- Risques contrés : 

- Explication : 

4. Mise en place de processus de gestion des certificats et de mécanismes de surveillance pour éviter les certificats non valides ou expirés

- Risques contrés : 

- Explication : 

5. Utilisation du DNSSEC pour garantir l'authenticité et l'intégrité des records DNS

- Risques contrés : 

- Explication : 

6. Analyses régulières pour détecter les activités suspectes et mise en place des mécanismes de détection des attaques de shadowing DNS

- Risques contrés : 

- Explication : 

7. Utilisation de solutions de mitigation des attaques DDoS, telles que des pare-feu, des filtres de trafic et des services de CDN

- Risques contrés : 

- Explication : 

8. Mise à jour régulière des logiciels et des systèmes d'exploitation pour appliquer les correctifs de sécurité et utilisation des solutions de détection d'intrusion

- Risques contrés : 

- Explication : 

9. Utilisation de logiciels antivirus et anti-malwares à jour, ainsi que des politiques de sécurité strictes pour limiter l'exposition aux malwares

- Risques contrés : 

- Explication : 

10. Mise en place de mécanismes de détection et de blocage des tunnels DNS non autorisés

- Risques contrés : 

- Explication : 

## Mise en place des contre mesures

1.

## Documentation des risques résiduels

## Maintenance 

## Bibliographie 

1. V. VAN DEN SCHRIECK, "[Synthèse et références pour la théorie : 4. DNS : Déploiement et sécurisation](https://moodle.ephec.be/mod/book/view.php?id=335557&chapterid=76291)", Année académique 2022-2023 et consultée le 8 Mai 2023

2. CSC, "[DNS : Une composante fondamentale trop souvent négligée, 1e partie – Qu’est-ce que le DNS et pourquoi est-il vulnérable ?](https://www.cscdbs.com/blog/dns-une-composante-fondamentale-trop-souvent-negligee-1e-partie/)", 8 Mai 2019 et consultée le 8 mai 2023

3. CSC, "[DNS : Une composante fondamentale trop souvent négligée, 2e Partie – Les quatre vulnérabilités DNS que vous devez connaître](https://www.cscdbs.com/blog/dns-une-composante-fondamentale-trop-souvent-negligee-2e-partie/)", 16 Mai 2019 et consultée le 8 mai 2023

4. CSC, "[DNS : Une composante fondamentale trop souvent négligée, 3e Partie – Six vulnérabilités DNS supplémentaires qui rendent la sécurité essentielle](https://www.cscdbs.com/blog/dns-une-composante-fondamentale-trop-souvent-negligee-3e-partie/)", 23 Mai 2019 et consultée le 8 mai 2023

5. CSC, "[DNS : Une composante fondamentale trop souvent négligée, 4e Partie – La menace croissante des piratages DNS et du domain-shadowing](https://www.cscdbs.com/blog/dns-une-composante-fondamentale-trop-souvent-negligee-4e-partie/)", 31 Mai 2019 et consultée le 8 mai 2023

6. CSC, "[DNS : Une composante fondamentale trop souvent négligée, 5e Partie – Atténuer les risques de 10 vulnérabilités DNS importantes](https://www.cscdbs.com/blog/dns-une-composante-fondamentale-trop-souvent-negligee-5e-partie/)", 6 Juin 2019 et consultée le 8 mai 2023

7. AFNIC, "[DNS : Types d'attaques et techniques de sécurisation](https://www.afnic.fr/wp-media/uploads/2021/01/DNS-types-dattaques-et-techniques-de-sécurisation.pdf)", Juin 2009 et consultée le 8 mai 2023

8. M.BUCKBEE - VARONIS, "[Guide de sécurité DNS](https://www.varonis.com/fr/blog/guide-de-securite-dns)", 2 Avril 2021 et consultée le 8 Mai 2023

9. S.BORTZMEYER - AFNIC, "[Sécurité du DNS et DNSSEC](https://www.bortzmeyer.org/files/jres2009-dnssec-article.pdf)", 2009 et consultée le 8 Mai 2023

10. WIKIPÉDIA, "[Sécurité du DNS](https://fr.wikipedia.org/wiki/Domain_Name_System#Sécurité_du_DNS)", 21 Avril 2023 et consultée le 8 Mai 2023

11. WIKIPÉDIA, "[Sécurité des systèmes d'information](https://fr.wikipedia.org/wiki/Sécurité_des_systèmes_d%27information)", 25 Mars 2023 et consultée le 8 Mai 2023

12. INTEL, "[Qu'est-ce qu'une attaque Zero Day ?](https://www.intel.fr/content/www/fr/fr/business/enterprise-computers/resources/what-is-a-zero-day-exploit.html)", N.A. et consultée le 8 Mai 2023

![image](https://user-images.githubusercontent.com/114411228/236679783-92b25a10-65de-4363-91b8-2df2b7728fc5.png)
![image](https://user-images.githubusercontent.com/114411228/236679803-d502d533-ce05-4075-9556-066c4e5d429b.png)
![image](https://user-images.githubusercontent.com/114411228/236679772-04d3b8f1-75e0-4849-84cc-f24ccebf93fb.png)
![image](https://user-images.githubusercontent.com/114411228/236679814-98d0a141-8cbe-4468-ad11-10efd8f1b99d.png)
![image](https://user-images.githubusercontent.com/114411228/236679933-0a6811d8-6081-46c6-a872-86b3839eaa60.png)

