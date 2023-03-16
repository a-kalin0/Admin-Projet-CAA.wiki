# Étudiant : Arthur Kalinowska
# Groupe : 2TL1 - 1

## Identification des besoins fonctionnels pour l'hébergement des containers

- Le service Cloud doit pouvoir héberger les conteneurs des différents services. 
- Le service Cloud doit respecter les démarches du développement durable.
- Le service Cloud doit être flexible pour la migration de données et sécurisé.
- Le service Cloud doit être composé de 2 parties : 
   * Une partie privée accessible uniquement aux employés de l'entreprise Woodytoys.
   * Une partie publique accessible aux employés et au public.

## Identification des besoins techniques découlant de l'étape précédente 

1. Hébergement de conteneurs : Besoin d'une infrastructure cloud compatible avec des technologies de conteneurisation telles que Docker. Cela peut se faire via une architecture de type CaaS (Containers as a Service) ou des VPS (Virtual Private Server).  
2. Respect des démarches du développement durable : Besoin d'une infrastructure cloud responsable par rapport à l'environnement, chose importante à prendre en compte actuellement.    
3. Flexibilité et sécurité : Besoin d'une infrastructure cloud avec une haute sécurité et facilitant la migration de données. 
4. Division de l'infrastructure en deux parties : public et privé. Cela peut se faire via l'utilisation d'un cloud hybride, qui se trouve entre le cloud privé et le cloud public.


## Identification des choix architecturaux à poser : [4]
   * Discussion des alternatives possibles  

1. VPS

Comme son nom l’indique, VPS signifie Virtual Private server. La technologie de virtualisation est le moyen par lequel un service est divisé en plusieurs serveurs virtuels. Même si un serveur dédié est partagé en plusieurs serveurs virtuels, ce dernier dispose de ces propres ressources. De ce fait, vous n’aurez pas à partager votre processeur, vos RAM et toutes autres données.

Un serveur VPS permet de disposer :

De performance garantie : En effet, vous disposez de vos propres ressources dédiés (CPU, RAM, stockage et bande passante)
Sécurité de votre site : Dans la mesure où vous disposez d’un environnement isolé, vous ne serez pas affecté par des problèmes pouvant atteindre d’autres clients partageant le même serveur dédié.
L’hébergement VPS est l’équilibre parfait entre prix, performances, sécurité, accessibilité et confidentialité.

Hébergement mutualisé vs hébergement VPS : différences
L’hébergement mutualisé signifie que votre site partagera le même serveur que de nombreux autres sites Web. Il s’agit généralement de la formule la moins chère, cependant elle est dotée de capacités limitées en termes de bande passante, d’administration et de performances.

A contrario, l’hébergement VPS offre plus de de possibilité, une plus grande personnalisation et de meilleures performances. Cependant, le prix est souvent plus onéreux. De plus, avec l’hébergement VPS, vous disposerez d’un plus grand espace disque et d’une plus grande disponibilité globale des ressources. En effet, cela est nécessaire si vous désirez développer votre activité.

L’hébergement VPS peut être une solution idéale lors du déploiement de votre site Web. Les avantages de l’utilisation d’un VPS sont les suivants :

Chaque serveur virtuel peut être redémarré indépendamment.
Chaque VPS a son propre système d’exploitation.
Le client peut choisir tout type de système d’exploitation selon ces besoins.
Un serveur virtuel est très stable et ne partage pas ces ressources avec d’autres clients.
L’hébergement VPS offre plus de liberté et de fonctionnalité que les hébergements mutualisés.
Un serveur virtuel permet d’héberger de nombreux sites Web.
Vous pouvez disposer d’un accès Root sur votre serveur.
Il existe également quelques inconvénients à l’utilisation d’un serveur VPS qui sont les suivants :

L’hébergement VPS est plus cher qu’un hébergement mutualisé.
Il est nécessaire de disposer de certaines connaissances afin d’administrer votre serveur.
Il faut avoir un minimum de connaissance en matière de sécurité, en effet un serveur mal configuré peut entraîner des failles de sécurité et rendre votre serveur virtuel ingérable.

2. CaaS

Les conteneurs en tant que service (CaaS) sont un [service cloud](https://www.redhat.com/fr/topics/cloud-computing/what-are-cloud-services) qui permet la gestion et le déploiement des applications au moyen d'une abstraction basée sur les conteneurs. Il est possible de déployer le CaaS sur site ou dans un cloud.

Parmi les services de [cloud computing](https://www.redhat.com/fr/topics/cloud), le CaaS est considéré comme une sous-catégorie de l'[IaaS (Infrastructure-as-a-Service)](https://www.redhat.com/fr/topics/cloud-computing/what-is-iaas) et se place entre l'IaaS et le [PaaS (Platform-as-a-Service)](https://www.redhat.com/fr/topics/cloud-computing/what-is-paas).

Les ressources fondamentales du CaaS sont les conteneurs, un mécanisme couramment utilisé pour le déploiement des [applications cloud-native](https://www.redhat.com/fr/topics/cloud-native-apps) et des [microservices](https://www.redhat.com/fr/topics/microservices/what-are-microservices). Le CaaS permet aussi d'améliorer la portabilité entre les environnements, qu'ils soient [hybrides](https://www.redhat.com/fr/topics/cloud-computing/what-is-hybrid-cloud) ou [multicloud](https://www.redhat.com/fr/topics/cloud-computing/what-is-multicloud).

Les conteneurs présentent de nombreux avantages :

Portabilité : les applications développées dans des conteneurs disposent de tout le nécessaire pour leur exécution et peuvent être déployées dans divers environnements, notamment dans des clouds [privés](https://www.redhat.com/fr/topics/cloud-computing/what-is-private-cloud) et [publics](https://www.redhat.com/fr/topics/cloud-computing/what-is-public-cloud). Avec des applications portables, vous gagnez en flexibilité, car vous pouvez déplacer plus facilement les charges de travail entre les environnements et les fournisseurs. 
Évolutivité : les conteneurs évoluent horizontalement, ce qui signifie que vous pouvez multiplier des conteneurs identiques dans un même cluster, pour l'étendre selon vos besoins. En limitant l'utilisation et les exécutions au strict nécessaire, vous pouvez réduire drastiquement les coûts. 
Efficacité : les conteneurs demandent moins de ressources que les [machines virtuelles](https://www.redhat.com/fr/topics/virtualization/what-is-a-virtual-machine), puisqu'ils n'ont pas besoin d'un système d'exploitation séparé. Il est possible d'exécuter plusieurs conteneurs sur un seul serveur et comme ils nécessitent moins de matériel bare metal, ils coûtent moins cher.
Sécurité renforcée : puisque les conteneurs sont isolés les uns des autres, si l'un d'eux est compromis, les autres ne sont pas affectés.Créez des [images maître](https://www.redhat.com/fr/topics/linux/what-is-a-golden-image) qui tiennent compte de vos pratiques et exigences en matière de sécurité, afin d'assurer la sécurité dans l'entreprise, même si celle-ci utilise plusieurs environnements cloud et infrastructures.
Vitesse : étant donné qu'ils sont autonomes vis-à-vis du système d'exploitation, les conteneurs ne mettent que quelques secondes à démarrer et à s'arrêter. Cela permet d'accélérer le développement et la vitesse d'exploitation, ainsi que de profiter d'une expérience utilisateur plus fluide et rapide.

Le [fournisseur](https://www.redhat.com/fr/topics/cloud-computing/what-are-cloud-providers) met à disposition le framework, ou la plateforme d'[orchestration](https://www.redhat.com/fr/topics/containers/what-is-container-orchestration), qui permet de déployer et [gérer](https://www.redhat.com/fr/topics/management) les conteneurs. C'est cette orchestration qui permet l'[automatisation](https://www.redhat.com/fr/topics/automation) des fonctions informatiques clés.

Le CaaS aide surtout les développeurs à créer des applications conteneurisées plus sécurisées et évolutives. Les utilisateurs peuvent acheter uniquement les ressources nécessaires (capacités de planification, équilibrage de charge, etc.), et ainsi économiser et gagner en efficacité.

Les conteneurs créent des environnements cohérents dans lesquels vous pouvez développer et fournir rapidement des applications qui s'exécutent partout.


* Justification du choix posé  

==> CaaS : Étant donné que l'on travaille avec des conteneurs pour utiliser les différents services, l'utilisation d'un CaaS pour le Cloud semble plus que logique. Comme vu plus haut, le fournisseur Cloud s'occupe du réseau, du stockage, de la gestion des serveurs, de la virtualisation, des conteneurs, etc... De plus, ce type d'architecture répond parfaitement aux critères du développement durable ainsi qu'à ceux du Cahier de Charges du projet.
    
* Traduction du choix d'architecture en schéma réseau  
     
     [Cliquez ici](https://github.com/a-kalin0/Admin-Projet-CAA/wiki/Schémas-réseaux-du-projet#schéma-infra)

## Choix des solutions d'hébergement
   * Détermination des critères de choix en regard des besoins [1][2][3][4]
   1. Respect des démarches du développement durable (énorme enjeu)
   2. Rapport qualité/prix correct  
   3. Évolutivité de l'espace de stockage (pour ne pas en louer inutilement)  
   4. Mise en place simple  
   5. Haute sécurité  

   * Identification des solutions possibles [5][6][7][13]
   
- Microsoft Azure

Il a été lancé le 1er février 2010, soit nettement plus tard que son principal concurrent, AWS. Azure est un service de cloud computing créé par Microsoft pour déployer, construire, tester et gérer des services et des applications par le biais des centres de données Microsoft. Il prend en charge différents langages de programmation, frameworks et outils, y compris des logiciels et systèmes tiers et spécifiques à Microsoft.
Il est gratuit au départ et suit un modèle de paiement à l’utilisation, ce qui signifie que vous ne payez que pour les services que vous choisissez.
Azure prend en charge plusieurs langages de programmation, notamment [Java](https://mobiskill.fr/emploi/developpeur-java/), [Node Js](https://mobiskill.fr/emploi/developpeur-node-js/) et [C#](https://mobiskill.fr/emploi/developpeur-c-2/).
Un autre avantage d’Azure est le nombre de centres de données qu’il possède dans le monde. Il existe 42 centres de données Azure répartis dans le monde entier, ce qui représente le nombre le plus élevé de centres de données pour une plateforme de cloud computing.

**Avantages**

– Sur le plan économique
Le stockage et la gestion des données nécessitent souvent une infrastructure informatique et des moyens humains coûteux pour l’entreprise. Cela est d’autant plus vrai lorsque la quantité de données est importante, car cette situation implique l’acquisition de centres de données et de serveur s. En outre, la gestion d’un centre de données exige également des mises à jour régulières du serveur, une surveillance constante de la température des appareils de stockage, ainsi qu’une consommation électrique élevée. Aussi, le choix de l’externalisation du stockage des données en mode SaaS permet à l’entreprise de diminuer certains coûts de façon substantielle. A cet égard, Azure propose des prix particulièrement attractifs pour les entreprises, ceux-ci étant adaptés notamment en fonction de la quantité de stockage et du type de services utilisés.

– Sur le plan de la sécurité
Azure porte une attention particulière aux questions de sécurité des données, dans un contexte de plus en plus exposé au piratage et aux contraintes normatives ([RGPD](https://www.cnil.fr/fr/rgpd-de-quoi-parle-t-on)). La société figure d’ailleurs comme le leader en matière de sécurité par rapport à ses principaux concurrents, en proposant une protection à plusieurs niveaux. C’est sans doute pourquoi, les institutions publiques françaises ont choisi de confier l’hébergement des données de santé à Microsoft Azure. Par ailleurs, les données conservées dans le cloud ne sont pas exposées aux risques inhérents à la gestion locale dans l’entreprise, comme les virus ou l’absence de sauvegarde sur le disque dur.

– Sur le plan qualitatif
Azure est également réputé pour la disponibilité et la qualité de de service. L’entreprise affiche en ce sens un score de 99,95 % en matière de « [Service Level Agreement](https://www.cio.com/article/2438284/outsourcing-sla-definitions-and-solutions.html) » (SLA), c’est-à-dire en ce qui concerne le niveau de qualité de service contractuellement exigé. Celui-ci est proche de la perfection, ce qui explique la montée en puissance de la firme.

– Sur le plan pratique
Outre le stockage des données permis par le cloud computing, Azure propose aussi d’autres services en lien avec les technologies propriétaires de Microsoft ou non. Ainsi, on trouve des services de networking, d’analyses de données, ou encore d’intégration, de développement mobile et web.

**Inconvénients**

Si Azure présente de nombreux avantages, la solution n’est cependant pas exempte d’inconvénients. Le premier, qui n’est pas propre à Microsoft Azure mais à toutes les plateformes cloud, tient à la dépendance à une connexion internet. Une absence ou une mauvaise connexion sont susceptibles d’altérer l’accès aux données ou aux services et, par conséquent, de porter atteinte à la bonne marche de l’entreprise. Le second inconvénient relève de l’expertise nécessaire au fonctionnement des éléments mobiles. Celui-ci peut être néanmoins surmonté en confiant la gestion du mode SaaS aux partenaires de Microsoft Azure. Enfin, le dernier inconvénient, et non des moindre, concerne la sécurité des données. L’externalisation du stockage des données confère au prestataire un accès illimité aux données stockées. Toutefois, ce risque s’amenuise devant les contraintes réglementaires et les obligations contractuelles du prestataire.

A la pesée avantages/inconvénients, les bénéfices de cette plateforme cloud dominent. C’est notamment la simplicité de la migration vers un mode SaaS qui séduira en premier lieu les éditeurs de logiciels, comme par exemple Lascom avec son [offre PLM Lascom Lime Cloud sous Microsoft Azure](https://www.lascom.fr/lascom-lime-cloud-un-plm-sous-microsoft-azure/). De nombreux logiciels peuvent en effet être hébergés et fonctionner sur Azure, permettant ainsi d’accélérer le lancement de projets clients. De nombreux cabinets de conseil comme ATEXO, mc²i ou Projexion peuvent aussi [accompagner les entreprises autour de ces enjeux IT](https://www.projexion.com/metier/conseil-systeme-information/).

- Amazon AWS

Amazon Web Services ou AWS (abréviation) est un fournisseur de services en cloud populaire qui offre des services à la demande, tels que le calcul, le stockage, la mise en réseau, la sécurité, les bases de données, etc., accessibles par Internet dans le monde entier, sans que l’utilisateur ait à gérer ou à surveiller ces ressources. Il est également polyvalent, sûr et fiable et est le plus recherché sur le marché en matière de cloud computing et de compétences matérielles. La raison principale en est la portée du marché d’Amazon Web Services, la qualité des services et du support qu’il fournit et les avantages qu’il offre.
Il est un leader mondial en termes de part de marché du cloud public et fournit des solutions de cloud dans 245 pays différents à travers le monde.  Il fournit plus de 200 services de cloud computing, qui touchent des domaines tels que l’informatique, la santé, la sécurité, l’environnement, l’éducation et la santé.

**Avantages**

Le fait qu’AWS possède plus de 10 ans d’expérience dans le cloud computing garantit de nombreux avantages de la plate-forme. Pas pour rien, de nombreuses organisations renommées confient leurs données, projets, analyses, rapports et même toute leur infrastructure à ce service. Les principaux avantages d’AWS sont:

Le réseau le plus large dans les centres de données du monde entier: il offre une grande fiabilité et sécurité dans ses services et dans l’infrastructure réseau qu’il propose à ses clients. Sa vaste expérience a également permis à la gamme de services qu’elle propose d’être beaucoup plus large que celle d’autres plates-formes similaires.
Excellente flexibilité pour les projets de développement: quel que soit le type de produit, de projet ou de solution que vous devez intégrer dans votre équipe de travail ou votre entreprise, vous trouverez dans AWS tous les services nécessaires pour le réaliser. Les outils sont très adaptables et faciles à personnaliser en fonction des besoins de chaque environnement.
Faible coût et opportunité d’économies: en n’ayant pas à investir dans la maintenance et la rénovation du matériel et des logiciels, vous pouvez vous concentrer sur les objectifs fondamentaux de votre entreprise ou organisation. De plus, AWS ne facture que l’utilisation des services et est évolutif, par exemple les prix et les fonctionnalités proposés par Amazon Elastic Compute Cloud.

**Inconvénients**


Bien que le potentiel d’AWS soit vraiment grand, il existe des cas dans lesquels les services, la structure de travail et la gestion de la plate-forme peuvent être négatifs. Par conséquent, en tenant compte des caractéristiques de votre entreprise, organisation ou projet, vous devez prendre en compte les inconvénients suivants que vous pourriez avoir lors de la migration vers le cloud AWS.

Très compliqué pour les utilisateurs inexpérimentés: si vous souhaitez effectuer des tâches simples ou créer un logiciel par vous-même et que vous n’avez aucune expérience, AWS n’est pas la meilleure option pour vous. Les outils sont un peu compliqués pour les utilisateurs débutants, dans ces cas il vaut mieux décider de créer un compte sur Google Cloud , ses outils sont plus faciles à utiliser.
Il n’est pas adapté à des environnements spécifiques: étant une plateforme aussi grande et variée, il est très facile de se perdre dans la quantité de services proposés et de laisser de côté le travail, le projet ou les besoins de l’entreprise. Si vous recherchez une plate-forme avec des outils pour les environnements réglementés, AWS n’est pas la plus adaptée.
Budget et planification des coûts difficiles: si dans certains cas, les frais d’utilisation peuvent être un avantage, dans d’autres non. Lorsque la planification des coûts est stricte, il peut être très difficile de déterminer le montant total des frais pour les services achetés , en particulier lorsque le flux de travail est plus intense.

- Digital Ocean 

Digital Ocean est une solution populaire de services en cloud dotée d’une infrastructure robuste et qui fournit de multiples services tels que des machines virtuelles, des équilibreurs de charge, des bases de données, des outils pour les développeurs, etc.

**Avantages**

- Prix abordable 



**Inconvénients**

- Planet Hoster

**Avantages**

Respect de l'environnement durable : 

Plutôt que de faire de longues phrases, nous vous proposons un listing des différentes mesures qui permettent de qualifier PlanetHoster d’hébergeur web vert :

Énergie provenant à 100% de barrages hydroélectriques pour alimenter son datacenter canadien
Utilisation d’énergies renouvelables pour l’alimentation de ses datacenters situés en France et en Suisse
Sélection des serveurs en fonction de leur efficacité énergétique
Éclairage LED dans les bureaux
Tri sélectif et bureau sans papiers
Dons à des organismes et associations caritatives
Incitation des employés de l’entreprise au covoiturage ou à l’utilisation d’un moyen de déplacement écoresponsable (vélo, transports en commun)

Service Clientèle : 

Sécurité et fiabilité : 

Optimisation : 

**Inconvénients**

Prix : 

- Hostinger

Les formules d’hébergement Cloud de Hostinger sont aussi faciles et simples à utiliser que leurs options d’hébergement partagé, mais elles sont dotées de fonctionnalités plus puissantes. Il semble qu’ils aient combiné les meilleures caractéristiques des VPS et de l’hébergement partagé pour créer leurs super formules d’hébergement Cloud.

Vous bénéficierez d’une sauvegarde quotidienne gratuite, d’un SSL gratuit à vie, d’une protection Cloudflare intégrée, d’une adresse IP dédiée… bref, de tout ce dont vous avez besoin. Avec leur support dédié disponible 24h/24 et 7j/7, vous n’aurez pratiquement pas à vous soucier du back-end, car Hostinger s’occupera de tout ça à votre place.

**Avantages**

Rapidité : 

Disponibilité : 

Service clientèle : 

Prix : 

https://www.bitcatcha.fr/hebergeur/hostinger/

**Inconvénients**

1. Pas de sauvegarde quotidienne

L’absence de cette fonctionnalité m’a littéralement brisé le cœur et m’a fait verser une petite larme. Nous étions tellement habitués à des sauvegardes quotidiennes avec les autres hébergeurs web que cela nous a procuré une sensation d’insécurité

Cette fonctionnalité est gratuite, mais uniquement lorsque l’on choisit leur formule d’hébergement partagé Business (qui coûte plus cher, évidemment) ou bien elle peut être achetée au prix de 0,99 €/mois. C’est dommage qu’elle ne soit pas gratuite avec la formule d’hébergement partagé Premium, mais voyez les choses ainsi : les prix de lancement de Hostinger sont déjà les plus bas du marché. Ils méritent de gagner un peu plus d’argent grâce à certaines fonctionnalités.

Si vous ne voulez pas payer plus cher pour les services de sauvegarde, rassurez-vous: Hostinger fournit une sauvegarde hebdomadaire gratuite pour tous ses comptes.

Ce n’est pas aussi bien qu’une sauvegarde quotidienne, mais c’est déjà ça et … c’est gratuit.


   * Classification des solutions identifiées en regard des critères, sur base d'éléments factuels référencés

 

   * Présentation du choix et justification de la solution sélectionnée  
   ==> Planet Hoster : Au regard des différents critères de l'entreprise, Planet Hoster semble être le plus approprié pour l'hébergement cloud.  
   ==> Ci dessous, un avis de test ainsi que le test complet sur ce lien : [ici](https://www.presse-citron.net/hebergeur/planethoster/)  

![image](https://user-images.githubusercontent.com/114411228/223373636-f5904b2b-13a8-4f77-9a35-38693937ea1f.png)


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
* [8] EDWARD JONES, "AWS vs Azure : Comparaison des géants du cloud computing", 11/01/2023, [lien url](https://kinsta.com/fr/blog/aws-vs-azure/#pourquoi-aws-vs-azure), 07/03/2023
* [9] RED HAT, "Le PaaS, qu'est-ce que c'est ?", 26/08/2022, [lien url](https://www.redhat.com/fr/topics/cloud-computing/what-is-paas), 06/03/2023
* [10] RED HAT, "L'Iaas, qu'est-ce que c'est ?", 22/06/2022, [lien url](https://www.redhat.com/fr/topics/cloud-computing/what-is-iaas), 06/03/2023
* [11] RED HAT, "Le SaaS, qu'est-ce que c'est ?", 25/03/2022, [lien url](https://www.redhat.com/fr/topics/cloud-computing/what-is-saas), 06/03/2023
* [12] RED HAT, "Le CaaS, qu'est-ce que c'est ?", 22/01/2020, [lien url](https://www.redhat.com/fr/topics/cloud-computing/what-is-caas), 06/03/2023
* [13] PRESSECITRON, "Meilleur hébergement Cloud : lequel choisir en 2023 ?", 2023, [lien url](https://www.presse-citron.net/hebergeur/cloud/), 06/03/2023
* [14] HEBERGEURCLOUD LES HÉBERGEURS CLOUD, "IaaS vs CaaS vs PaaS vs FaaS vs SaaS – Quelle différence entre les services de cloud computing ?", 13/12/2022, [lien url](https://www.hebergeurcloud.com/difference-iaas-caas-paas-faas-saas/), 06/03/2023
* [15] RED HAT, "Types de cloud computing", 15/03/2018, [lien url](https://www.redhat.com/fr/topics/cloud-computing/public-cloud-vs-private-cloud-and-hybrid-cloud), 06/03/2023 