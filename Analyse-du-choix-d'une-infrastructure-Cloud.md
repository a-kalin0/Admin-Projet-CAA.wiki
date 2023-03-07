# Étudiant : Arthur Kalinowska
# Groupe : 2TL1 - 1

## Identification des besoins fonctionnels pour l'hébergement des containers
- Délocalisation des services (DNS, Mail, Web) de l'entreprise dans un service Cloud.

## Identification des besoins techniques découlant de l'étape précédente 
- Le service Cloud doit pouvoir héberger les conteneurs des différents services. 
- Le service Cloud doit respecter les démarches du développement durable.
- Le service Cloud doit être composé de 2 parties : 
   * Une partie privée accessible uniquement aux employés de l'entreprise Woodytoys.
   * Une partie publique accessible aux employés et au public.

## Identification des choix architecturaux à poser : [4]
   * Discussion des alternatives possibles  
   1. IaaS (Infrastructure as a Service) : [10][15]  
      > L'IaaS (Infrastructure-as-a-Service), ou services d'infrastructure cloud, est une forme de cloud computing où l'infrastructure informatique est fournie aux utilisateurs finaux sur Internet. L'IaaS est généralement associée à l'informatique serverless.  
   2. CaaS (Contenair as a Service) : [12][15]  
        
   3. PaaS (Platform as a Service) : [9][15]  
        
   4. SaaS (Software as a Service) : [11][15]  
        

   * Justification du choix posé  
     ==> CaaS : 

   * Traduction du choix d'architecture en schéma réseau  
     

## Choix des solutions d'hébergement
   * Détermination des critères de choix en regard des besoins [1][2][3][4]
   1. Respect des démarches du développement durable (énorme enjeu)
   2. Rapport qualité/prix correct  
   3. Évolutivité de l'espace de stockage (pour ne pas en louer inutilement)  
   4. Mise en place simple  
   5. Haute sécurité  

   * Identification des solutions possibles [5][6][7][13]
   1. Digital Ocean 
   2. Planet Hoster
   3. O2Switch
   4. Infomaniak
   5. Ex2
   6. Hostinger
   7. LWS
   8. pCloud
   9. Google Drive

   * Classification des solutions identifiées en regard des critères, sur base d'éléments factuels référencés

   * Présentation du choix et justification de la solution sélectionnée
   ==> Planet Hoster 

## Synthèse de la solution finale et de son architecture : Description de l'ensemble et identification des éléments importants de l'infrastructure.


## Bibliographie 
* Exemple : NOM PRENOM AUTEUR, "titre article", date de publication ou de dernière modification (N.A. si pas), lien url, dernière date de consultation
* [1] ALFA-SAFETY EXPERTS CLOUD ET DEVOPS, "Notre expertise Cloud", 2023, [lien url](https://www.alfa-safety.fr/hebergement-cloud/), 06/03/2023
* [2] BLOGUE EN RÉFÉRENCEMENT WEB (SEO) MÉDIAs SOCIAUX ET MARKETING INTERNET, "Les 6 principes à suivre pour une efficacité du Cloud Computing", 2023, [lien url](https://www.dannykronstrom.com/blog-marketing-web/6-principes-cloud-computing/), 06/03/2023
* [3] CENTRE D'ARCHITECTURE CLOUD, "Bonnes pratiques et architecture de référence pour la conception de VPC", 2023, [lien url](https://cloud.google.com/architecture/best-practices-vpc-design?hl=fr), 06/03/2023
* [4] WIKIPÉDIA L'ENCYCLOPÉDIE LIBRE, "Cloud computing, Informatique en nuage", 10/02/2023, [lien url](https://fr.wikipedia.org/wiki/Cloud_computing), 06/03/2023
* [5] PRESSECITRON, "Stockage en ligne gratuit : top 6 des meilleurs clouds vraiment gratuit en 2023", 2023, [lien URL](https://www.presse-citron.net/stockage-en-ligne/cloud-gratuit/), 06/03/2023
* [6] PRESSECITRON, "Hébergeur web écologique : quel hébergement choisir ?", 2023, [lien url](https://www.presse-citron.net/hebergeur/ecologique/), 06/03/2023
* [7] BACK4APP, "Qu'est ce que Digital Ocean", 2022, [lien url](https://blog.back4app.com/fr/quest-ce-que-digital-ocean/), 06/03/2023
* [8] HASHDORK, "10 meilleures alternatives Heroku (gratuites, open source et premium)", 1/12/2022, [lien url](https://hashdork.com/fr/best-heroku-alternatives/), 06/03/2023
* [9] RED HAT, "Le PaaS, qu'est-ce que c'est ?", 26/08/2022, [lien url](https://www.redhat.com/fr/topics/cloud-computing/what-is-paas), 06/03/2023
* [10] RED HAT, "L'Iaas, qu'est-ce que c'est ?", 22/06/2022, [lien url](https://www.redhat.com/fr/topics/cloud-computing/what-is-iaas), 06/03/2023
* [11] RED HAT, "Le SaaS, qu'est-ce que c'est ?", 25/03/2022, [lien url](https://www.redhat.com/fr/topics/cloud-computing/what-is-saas), 06/03/2023
* [12] RED HAT, "Le CaaS, qu'est-ce que c'est ?", 22/01/2020, [lien url](https://www.redhat.com/fr/topics/cloud-computing/what-is-caas), 06/03/2023
* [13] PRESSECITRON, "Meilleur hébergement Cloud : lequel choisir en 2023 ?", 2023, [lien url](https://www.presse-citron.net/hebergeur/cloud/), 06/03/2023
* [14] HEBERGEURCLOUD LES HÉBERGEURS CLOUD, "IaaS vs CaaS vs PaaS vs FaaS vs SaaS – Quelle différence entre les services de cloud computing ?", 13/12/2022, [lien url](https://www.hebergeurcloud.com/difference-iaas-caas-paas-faas-saas/), 06/03/2023
* [15] RED HAT, "Types de cloud computing", 15/03/2018, [lien url](https://www.redhat.com/fr/topics/cloud-computing/public-cloud-vs-private-cloud-and-hybrid-cloud), 06/03/2023 