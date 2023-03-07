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
      > Les conteneurs en tant que service (CaaS) sont un service cloud qui permet la gestion et le déploiement des applications au moyen d'une abstraction basée sur les conteneurs. Il est possible de déployer le CaaS sur site ou dans un cloud. Le CaaS aide surtout les développeurs à créer des applications conteneurisées plus sécurisées et évolutives. Les utilisateurs peuvent acheter uniquement les ressources nécessaires (capacités de planification, équilibrage de charge, etc.), et ainsi économiser et gagner en efficacité.
  
   3. PaaS (Platform as a Service) : [9][15]  
      > Le PaaS (Platform-as-a-Service) est une forme de cloud computing dans laquelle la plateforme logicielle est fournie par un tiers. D'abord destiné aux développeurs et aux programmeurs, le PaaS permet à l'utilisateur de développer, d'exécuter et de gérer ses propres applications, sans avoir à créer ni entretenir l'infrastructureou la plateforme généralement associée au processus. Les plateformes PaaS peuvent s'exécuter dans le cloud ou sur site. En ce qui concerne les offres gérées, le fournisseur héberge le matériel et les logiciels sur sa propre infrastructure et met à disposition de l'utilisateur une plateforme via Internet, sous la forme d'une solution intégrée, d'une pile de solutions ou d'un service.  
   4. SaaS (Software as a Service) : [11][15]  
      > Le SaaS (Software-as-a-Service) est une forme de cloud computing qui permet de fournir une application cloud, avec ses plateformes et son infrastructure sous-jacentes, aux utilisateurs finaux via un navigateur Internet. Cette solution est particulièrement adaptée aux grandes entreprises, aux petites structures ou aux particuliers qui
 ne souhaitent pas acheter ou entretenir une infrastructure, des plateformes et des logiciels sur site,
 préfèrent une gestion plus simple des coûts par les coûts d'exploitation (OpEx), plutôt que par les dépenses d'investissement (CapEx),
 rencontrent des problèmes relativement courants,
 privilégient les modèles de souscription pour les logiciels.  
   * Comparaison entre ces 4 solutions possibles

IaaS | CaaS | PaaS | SaaS
-----|------|------|-----
Data|Data|Data|**Data**
Application|Application|Application|**Application**
Runtime|Runtime|**Runtime**|**Runtime**
Container Tech|**Container Tech**|**Container Tech**|**Container Tech**
Operating System|**Operating System**|**Operating System**|**Operating System**
**Virtualization**|**Virtualization**|**Virtualization**|**Virtualization**
**Servers**|**Servers**|**Servers**|**Servers**
**Storage**|**Storage**|**Storage**|**Storage**
**Network**|**Network**|**Network**|**Network**

Légende : **Géré par le fournisseur Cloud** / Géré par le client 


   * Justification du choix posé  
     ==> CaaS : Étant donné que l'on travaille avec des conteneurs pour utiliser les différents services, l'utilisation d'un CaaS pour le Cloud semble plus que logique. Comme vu plus haut, le fournisseur Cloud s'occupe du réseau, du stockage, de la gestion des serveurs, de la virtualisation, des conteneurs, etc... De plus, ce type d'architecture répond parfaitement aux critères du développement durable ainsi qu'à ceux du Cahier de Charges du projet. [14]
    ==> Image tirée de la source numéro 14 représentant les différents avantages du CaaS
    
![image](https://user-images.githubusercontent.com/114411228/223367367-ffb8c9a3-bca2-4d5c-868a-c260bc2d22d5.png)


   * Traduction du choix d'architecture en schéma réseau  
     
     [lien url](https://github.com/a-kalin0/Admin-Projet-CAA/wiki/Schémas-réseaux-du-projet#schéma-infra)

## Choix des solutions d'hébergement
   * Détermination des critères de choix en regard des besoins [1][2][3][4]
   1. Respect des démarches du développement durable (énorme enjeu)
   2. Rapport qualité/prix correct  
   3. Évolutivité de l'espace de stockage (pour ne pas en louer inutilement)  
   4. Mise en place simple  
   5. Haute sécurité  

   * Identification des solutions possibles [5][6][7][13]
   1. Digital Ocean  
> Digital Ocean est une solution de service en cloud populaire, dotée d’une infrastructure robuste et offrant de multiples services. Il est principalement utilisé pour l’hébergement d’applications et de sites web et est préféré par les utilisateurs en raison de sa facilité d’utilisation. Les centres de données Digital Ocean offrent un haut niveau de sécurité pour les applications. [7]
   2. Planet Hoster  
> Comme son nom l’indique, PlanetHoster est un hébergeur web tourné vers la préservation de notre planète et donc de l’environnement. En plus de la mise en place de pas mal d’actions écologiques, PlanetHoster propose un service de qualité, le tout à un prix abordable. [6]  
   3. O2Switch  
> Après avoir réalisé pas mal de recherches et de tests, o2switch nous semble être le meilleur hébergeur web écologique de 2023. En optant pour cet hébergeur web français, sachez tout d’abord que vous allez opter pour la simplicité. En effet, contrairement à la grande majorité de ses concurrents, o2switch ne propose qu’une seule offre d’hébergement web. L’écologie, ça passe aussi par la sobriété. [6]  
   4. Infomaniak  
> Infomaniak est un autre hébergeur à considérer si vous cherchez une entreprise écoresponsable. Bien que ce ne soit pas mis en avant au travers de son logo, son nom ou une offre dédiée, énormément de choses sont mises en place par l’hébergeur en 2023 (retrouvez plus de détails en fin de présentation). Infomaniak proposes des hébergements mutualisés et Cloud. Vous retrouverez des offres capables de répondre aux besoins d’un particulier tout comme une entreprise de grande taille. [6]  
   5. Microsoft Azure  
>Azure est la plateforme de services cloud de Microsoft. Il offre des services d'hébergement cloud de base tels que des machines virtuelles, des services cloud avancés tels que le déploiement alimenté par le moteur Kubernetes, l'apprentissage automatique, des services de bot alimentés par l'IA, etc. [8]  
   6. Hostinger  
> Vous êtes à la recherche du meilleur hébergement Cloud en terme de rapport qualité/prix ? Si la réponse est oui, Hostinger est définitivement le prestataire à privilégier. L’entreprise basée en Lituanie dispose d’un grand nombre de datacenters à travers le monde (dont la majorité en Europe) et surtout, elle propose des plans répondant à tous les besoins, avec des prix défiants toute concurrence. [13]  
   7. LWS  
>LWS est au même titre que OVH, un hébergeur qui opère en France. L’ensemble de ses équipes sont basés à Paris, tout comme les serveurs de l’entreprise. Vous allez donc pouvoir profiter d’un service totalement français. [13]
   8. pCloud  
> Le meilleur stockage en ligne gratuit en 2023 est pCloud. Encore inconnu au bataillon il y a quelques années, il fait aujourd’hui figure de référence sur le marché du cloud. [5]  
   9. Google Drive  
> Dans ce classement de meilleurs stockages cloud gratuits de 2023, impossible de passer à côté de Google Drive. Mondialement connu, le service de stockage en ligne de Google est efficace et très simple à activer. Dès que vous avez un compte Gmail, Youtube ou Google, vous aurez accès à votre “Drive” dans lequel vous aurez, de base, un stockage en ligne gratuit de 15 Go. Contrairement à pCloud, celui-ci ne peut pas être augmenté en réalisant des tâches ou en partageant un lien de parrainage avec des amis. [5]  
   10. AWS
> Amazon Web Services (AWS) est un fournisseur de services cloud qui utilise la propre infrastructure et l’expérience d’Amazon. Plutôt qu’une division de l’entreprise, comme Azure de Microsoft, AWS est une filiale d’Amazon.
 AWS propose une large gamme de services cloud, de l’hébergement et du déploiement de base à l’analyse, la blockchain, l’apprentissage automatique, etc. [8]    

   * Classification des solutions identifiées en regard des critères, sur base d'éléments factuels référencés

   ==> Niveau écologie et respect du développement durable : Les tops sont Planet Hoster, O2switch, Infomaniak et les flops sont AWS et Azure.  
   ==> Niveau rapport qualité/prix : Les tops sont Hostinger, Planet Hoster, Infomaniak, Azure, AWS et les flops sont Google Drive et pCloud.  
   ==> Niveau évolutivité, simplicité et sécurité/fiabilité : Les tops sont Planet Hoster, Infomaniak, Azure, AWS et Hostinger tandis que les flops sont Google Drive et pCloud.  

   * Présentation du choix et justification de la solution sélectionnée  
   ==> Planet Hoster : Au regard des différents critères de l'entreprise, Planet Hoster semble être le plus approprié pour l'hébergement cloud.  
   ==> Ci dessous, un avis de test ainsi que le test complet sur ce lien : [ici](https://www.presse-citron.net/hebergeur/planethoster/)  

![image](https://user-images.githubusercontent.com/114411228/223373636-f5904b2b-13a8-4f77-9a35-38693937ea1f.png)


## Synthèse de la solution finale et de son architecture : Description de l'ensemble et identification des éléments importants de l'infrastructure.

Le choix final se porte donc sur Planet Hoster comme hébergeur cloud qui n'est certes pas aussi populaire que Azure et AWS, mais qui respecte déjà des engagements écologiques là où les grosses sociétés sont à la peine pour le moment. Il offre aussi une migration gratuite, ce qui peut être un plus pour des petites entreprises. Enfin, les CaaS offrent une légèreté et une facilité de migration qui n'est pas à négliger dans le cadre de Woodytoys.

## Bibliographie 
* Exemple : NOM PRENOM AUTEUR, "titre article", date de publication ou de dernière modification (N.A. si pas), lien url, dernière date de consultation
* [1] ALFA-SAFETY EXPERTS CLOUD ET DEVOPS, "Notre expertise Cloud", 2023, [lien url](https://www.alfa-safety.fr/hebergement-cloud/), 06/03/2023
* [2] BLOGUE EN RÉFÉRENCEMENT WEB (SEO) MÉDIAs SOCIAUX ET MARKETING INTERNET, "Les 6 principes à suivre pour une efficacité du Cloud Computing", 2023, [lien url](https://www.dannykronstrom.com/blog-marketing-web/6-principes-cloud-computing/), 06/03/2023
* [3] CENTRE D'ARCHITECTURE CLOUD, "Bonnes pratiques et architecture de référence pour la conception de VPC", 2023, [lien url](https://cloud.google.com/architecture/best-practices-vpc-design?hl=fr), 06/03/2023
* [4] WIKIPÉDIA L'ENCYCLOPÉDIE LIBRE, "Cloud computing, Informatique en nuage", 10/02/2023, [lien url](https://fr.wikipedia.org/wiki/Cloud_computing), 06/03/2023
* [5] PRESSECITRON, "Stockage en ligne gratuit : top 6 des meilleurs clouds vraiment gratuit en 2023", 2023, [lien URL](https://www.presse-citron.net/stockage-en-ligne/cloud-gratuit/), 06/03/2023
* [6] PRESSECITRON, "Hébergeur web écologique : quel hébergement choisir ?", 2023, [lien url](https://www.presse-citron.net/hebergeur/ecologique/), 06/03/2023
* [7] BACK4APP, "Qu'est ce que Digital Ocean", 2022, [lien url](https://blog.back4app.com/fr/quest-ce-que-digital-ocean/), 06/03/2023
* [8] EDWARD JONES, "AWS vs Azure : Comparaison des géants du cloud computing", 11/01/2023, [lien url](https://kinsta.com/fr/blog/aws-vs-azure/#pourquoi-aws-vs-azure), 07/03/2023
* [9] RED HAT, "Le PaaS, qu'est-ce que c'est ?", 26/08/2022, [lien url](https://www.redhat.com/fr/topics/cloud-computing/what-is-paas), 06/03/2023
* [10] RED HAT, "L'Iaas, qu'est-ce que c'est ?", 22/06/2022, [lien url](https://www.redhat.com/fr/topics/cloud-computing/what-is-iaas), 06/03/2023
* [11] RED HAT, "Le SaaS, qu'est-ce que c'est ?", 25/03/2022, [lien url](https://www.redhat.com/fr/topics/cloud-computing/what-is-saas), 06/03/2023
* [12] RED HAT, "Le CaaS, qu'est-ce que c'est ?", 22/01/2020, [lien url](https://www.redhat.com/fr/topics/cloud-computing/what-is-caas), 06/03/2023
* [13] PRESSECITRON, "Meilleur hébergement Cloud : lequel choisir en 2023 ?", 2023, [lien url](https://www.presse-citron.net/hebergeur/cloud/), 06/03/2023
* [14] HEBERGEURCLOUD LES HÉBERGEURS CLOUD, "IaaS vs CaaS vs PaaS vs FaaS vs SaaS – Quelle différence entre les services de cloud computing ?", 13/12/2022, [lien url](https://www.hebergeurcloud.com/difference-iaas-caas-paas-faas-saas/), 06/03/2023
* [15] RED HAT, "Types de cloud computing", 15/03/2018, [lien url](https://www.redhat.com/fr/topics/cloud-computing/public-cloud-vs-private-cloud-and-hybrid-cloud), 06/03/2023 