## Identification des biens à protéger [1][2][3][4][5][6]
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

## Identification des risques associés à chaque menace [1][2][3][4][5][6]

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

## Classification des menaces en fonction des risques [2][3][4][5][6]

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

==> Remarques : L'évaluation des probabilités, impact et du risques des menaces se base sur un point de vue subjectif et sur une brève analyse des sources de la Bibliographie. Elles peuvent être incorrectes.

## Contres mesures pour les risques identifiés

1. Authentification à plusieurs facteurs (MFA) [13]

   - Risques contrés : ID SPOOFING 

   - Explication : L’authentification à multiples facteurs (MFA) est une méthode de sécurité qui se base sur la gestion des identités et qui impose plusieurs formes d’identification pour avoir accès aux ressources et données. Elle permet aux entreprises de surveiller et protéger leurs informations et réseaux les plus vulnérables. Elle présente de nombreux avantages au niveau tels que la simplicité d'utilisation, la sécurité renforcée ou la diversité des méthodes d'authentification (SMS, Appel, ...).

2. Mise en place de contrôles de sécurité pour surveiller et prévenir les attaques de cache poisoning [3][14]

   - Risques contrés : CACHE POISONING

   - Explication : Il existe deux types de surveillances possibles pour prévenir les attaques de cache poisoning. La première dite passive qui consiste à surveiller le traffic ARP afin de détecter toute incohérence possible. La seconde, active consiste à envoyer nous-mêmes des paquets falsifiés afin de détecter nos propres failles réseau et ainsi les corriger. On pourrait aussi utiliser le chiffrement pour crypter nos données er ainsi empêcher une quelconque fuite en cas d'intrusion.

3. Suivi des bonnes pratiques de gestion des noms de domaine et audits réguliers [3][15]

   - Risques contrés : MAUVAISE GESTION DES NOMS DE DOMAINES

   - Explication : Les bonnes pratiques de gestion de nom de domaine garantiront une intégrité et une disponibilité des services réseaux. Ne pas suivre ces pratiques peut être très dangereux pour votre entreprise.

4. Mise en place de processus de gestion des certificats et de mécanismes de surveillance pour éviter les certificats non valides ou expirés [3][16]

   - Risques contrés : MAUVAISE GESTION DES CERTIFICATS NUMÉRIQUES

   - Explication : Une bonne gestion de vos certificats numériques garantit que votre réseau et vos sites web sont sécurisées et respectent les pratiques en matière de sécurité. Il est donc important de mettre en place des mécanismes détectant les possibles expirations de certificats. 

5. Utilisation du DNSSEC pour garantir l'authenticité et l'intégrité des records DNS [1][3][9][17]

   - Risques contrés : PIRATAGE DNS

   - Explication : Le Domain Name System Security Extensions est un protocole de communication standardisé permettant de résoudre des problèmes de sécurité liés au DNS. Se basant sur la cryptographie asymétrique, il permet de garantir une authenticité des données.

6. Analyses régulières pour détecter les activités suspectes et mise en place des mécanismes de détection des attaques de shadowing DNS [18]

   - Risques contrés : SHADOWING DNS

   - Explication : Les analyses régulières permettent une meilleure surveillance du réseau. Les mécanismes de détection d'attaques augmenteront de manière significative la sécurité et la surveillance du réseau.

7. Utilisation de solutions de mitigation des attaques DDoS, telles que des pare-feu, des filtres de trafic et des services de CDN [1][19][20]

   - Risques contrés : DÉNI DE SERVICE (DDOS)

   - Explication : Les bonnes pratiques de limitations d'attaques DDoS peuvent permettre de minimiser le nombre d'attaques et leurs impacts sur nos différents services. Il existe aussi des logiciels permettant de contrer les attaques DDoS, les caractéristiques d'un de ces bons logiciels reposent sur : la détection, la dérivation, le filtrage et l'analyse.

8. Mise à jour régulière des logiciels et des systèmes d'exploitation pour appliquer les correctifs de sécurité et utilisation des solutions de détection d'intrusion []

   - Risques contrés : ATTAQUES ZERO-DAY

   - Explication : Mettre à jour dès que possible les logiciels et systèmes d'exploitations permet un patch d'éventuels bugs ou failles de sécurité exploitables. Les solutions de détection d'intrusion quant à elles permettent de prévenir d'éventuels attaques qui pourraient passer inaperçues.

9. Utilisation de logiciels antivirus et anti-malwares à jour, ainsi que des politiques de sécurité strictes pour limiter l'exposition aux malwares [3][21]

   - Risques contrés : MALWARES

   - Explication : L'utilisation d'un logiciel pouvant contrer les virus et les malwares peut s'avérer très importante de nos jours.

10. Mise en place de mécanismes de détection et de blocage des tunnels DNS non autorisés [2][3][4][5][6]

    - Risques contrés : TUNNELING DNS

    - Explication : Comme dit précedemment, les mécanismes de détection contribuent grandement à la sécurité de votre réseau.

## Mise en place des contre mesures

1. Authentification à plusieurs facteurs (MFA) 

==>

2. Mise en place de contrôles de sécurité pour surveiller et prévenir les attaques de cache poisoning

==>

3. Suivi des bonnes pratiques de gestion des noms de domaine et audits réguliers

==>

4. Mise en place de processus de gestion des certificats et de mécanismes de surveillance pour éviter les certificats non valides ou expirés
 
==>

5. Utilisation du DNSSEC pour garantir l'authenticité et l'intégrité des records DNS

==> 

6. Analyses régulières pour détecter les activités suspectes et mise en place des mécanismes de détection des attaques de shadowing DNS

==>

7. Utilisation de solutions de mitigation des attaques DDoS, telles que des pare-feu, des filtres de trafic et des services de CDN

==>

8. Mise à jour régulière des logiciels et des systèmes d'exploitation pour appliquer les correctifs de sécurité et utilisation des solutions de détection d'intrusion

==> 

9. Utilisation de logiciels antivirus et anti-malwares à jour, ainsi que des politiques de sécurité strictes pour limiter l'exposition aux malwares

==> 

10. Mise en place de mécanismes de détection et de blocage des tunnels DNS non autorisés
 
==>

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

13. MICROSOFT, "[Qu’est-ce que l’authentification à 2 facteurs ?](https://www.microsoft.com/fr-ca/security/business/security-101/what-is-two-factor-authentication-2fa#:~:text=Forum%20aux%20questions-,Définition,et%20réseaux%20les%20plus%20vulnérables.)", N.A. et consultée le 9 Mai 2023

14. OKTA, "[ARP poisoning ou empoisonnement ARP : définition, techniques, défense et prévention](https://www.okta.com/fr/identity-101/arp-poisoning/)", 14 Février 2023 et consultée le 9 Mai 2023

15. TONIA - EURODNS, "[Guide ultime des bonnes pratiques de gestion des domaines](https://www.eurodns.com/fr/blog/meilleures-pratiques-gestion-noms-domaines)", 12 Juillet 2021 et consultée le 9 Mai 2023

16. SERVICENOW , "[Qu’est-ce que la gestion des certificats ?](https://www.servicenow.com/fr/products/it-operations-management/what-is-certificate-management.html)", N.A. et consultée le 9 Mai 2023

17. NAMESHIELD, "[DNSSEC](https://www.nameshield.com/ressources/lexique/dnssec/)", N.A. et consultée le 9 Mai 2023

18. MICROSOFT, "[Alertes de sécurité - guide de référence](https://learn.microsoft.com/fr-fr/azure/defender-for-cloud/alerts-reference)", N.A. et consultée le 9 Mai 2023

19. CLOUDFARE, "[Cinq bonnes pratiques pour
mitiger les attaques DDoS
](https://www.cloudflare.com/resources/assets/slt3lc6tev37/bNnFz1PMZtHvYsCWrl3n1/c07b58844229c70c852fd2032c882032/Whitepaper_Five-Best-Practices-for-Mitigating-DDoS-Attacks_FR_2020-06-17.pdf)", 17 Juin 2020 et consultée le 9 Mai 2023

20. GEEKFLARE, "[Top 12 des protections DDoS basées sur le cloud pour les sites Web de petites et petites entreprises](https://geekflare.com/fr/ddos-protection-service/)", 15 Décembre 2022 et consultée le 9 Mai 2023

21. MALWAREBYTES "[Antivirus](https://fr.malwarebytes.com/antivirus/)", N.A. et consultée le 9 Mai 2023