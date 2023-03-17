# Étudiant : Anthony Iv 
# Groupe : 2TL1-1


## Identification dans le cahier des charges des fonctionnalités et demandes liée au service

Sur base du cahier de charge, les besoins suivants ont pu être trouvés :

* Fournir une adresse mail à chacun des employés dans le format [nom.prenom@woodytoys.be](mailto:nom.prenom@woodytoys.be).
* Disposer d'adresses mail génériques : [contact@woodytoys.be](mailto:contact@woodytoys.be) et [b2b@woodytoys.be](mailto:b2b@woodytoys.be).
   - contact@woodytoys.be : redirige vers le secrétariat
   - b2b@woodytoys.be : redirige vers les commerciaux.
* Les employés doivent pouvoir consulter leur courrier électronique à partir des postes de l'entreprise.
* Les employés doivent être en mesure d'envoyer des e-mails à l'aide d'un client mail classique depuis les postes de l'entreprise.
* Les employés doivent être en mesure d'utiliser leur courrier électronique en déplacement ou à domicile.

## Identification des besoins techniques

Pour répondre aux besoins identifiés plus haut, il faudra mettre en place les éléments techniques suivants : 

* Un serveur POP et IMAP pour la consultation des mails.
* Un serveur SMTP pour l'envoi et gestion des mails.

## Identification des choix architecturaux

Dans le but de maintenir la cohérence avec la vision du projet, qui consiste à avoir des services répartis sur plusieurs serveurs distincts, nous avons décidé de séparer les services de gestion des mails et de consultation en deux conteneurs distincts, considérés comme deux serveurs différents. Il ne sera pas nécessaire qu'un logiciel serveur soit capable d'utiliser les deux protocoles.

* ### Critère principaux : 
  - La sécurité est une priorité absolue, les services devront être capables d'utiliser SSL pour garantir la confidentialité des données. La rapidité est également un critère important à prendre en compte.
  - Dans le cadre de son engagement en faveur du développement durable, l'entreprise privilégiera l'utilisation de logiciels légers.
  - La popularité du logiciel est importante car elle permet d'avoir plus d'informations disponibles sur celui-ci. De plus, un logiciel populaire est potentiellement moins sujet à des failles importantes.
  - Les logiciels en accès libre seront privilégiés car ils sont gratuits. Le logiciel devra être en constante évolution pour garantir la correction de potentielles failles.

* ### Critère POP/IMAP : 
  - Le logiciel prendra en charge l'IPv6 afin de permettre une éventuelle migration vers des serveurs ne supportant que ce protocole à l'avenir.
  - Les employés auront le choix de la manière dont ils souhaitent consulter leurs courriels grâce au support des deux protocoles.

* ### Critère SMTP : 
  - Étant donné que l'entreprise ne fournit que des courriels à ses employés, il ne sera pas nécessaire d'utiliser un logiciel spécialisé dans la gestion de grandes quantités de comptes courriels sur le serveur. En effet, une telle caractéristique pourrait être préjudiciable car elle pourrait consommer des ressources supplémentaires inutilement.

* ### Implication des 2 serveurs mail :

   En séparant les services de gestion et la consultation des mails, cela pourrait :

   1. Répartir la charge de "travail" : Si le service mail est très utilisé, la séparation des deux services peut permettre de répartir la charge entre les deux serveurs, ce qui peut améliorer les performances globales du système.

   2. Simplifier la gestion : La séparation des deux services peut faciliter la gestion et la maintenance du système. Par exemple, il est plus facile de mettre à jour ou de réparer un seul serveur à la fois plutôt que de devoir tout faire en même temps.

   3. Un coût supplémentaire : La séparation des deux services implique la création et la gestion de deux serveurs distincts, ce qui peut entraîner des coûts supplémentaires en termes d'infrastructure et de personnel.

Ensuite, le service mail de Woodytoys sera agencé de manière a ce que en plus des employés, les utilisateurs externes aient accès à celui-ci. C'est pourquoi il sera dans la DMZ au côté du DNS et service web. 
La DMZ sera quant à elle protégée par un firewall pour empêcher le trafic/mail indésirable d'accéder à d'autres parties du réseau ainsi que la gestion de spams et protection contre les attaques.

La base de donnée sera donc accessible au service mail pour différents raisons:

* La vérification des identifiants des utilisateurs : Lorsqu'un utilisateur va envoyer un e-mail à partir de son compte de messagerie, le serveur mail doit vérifier si les identifiants fournis sont corrects. Pour cela, le serveur mail doit interroger la base de données pour vérifier si l'utilisateur est authentifié.
* Gestion des boîtes mails : Les boîtes mails sont généralement stockées dans une base de données. Le serveur de messagerie doit accéder à la base de données pour lire ou écrire des messages dans la boîte aux lettres.
* Filtrage de spam : Les serveurs de messagerie utilisent souvent des filtres de spam pour bloquer les messages indésirables. Les filtres de spam peuvent utiliser des listes noires et des listes blanches pour déterminer quels messages sont autorisés ou bloqués. Ces listes seraient stocké dans la base de données.

Les ports utilisés par le service mail seront les ports 25 et 587 pour SMTP, le port 143 pour IMAP et finalement l'utilisation du port 465 SSL qui permet d'assurer que les informations sensibles telles que les noms d'utilisateur, les mots de passe et les messages électroniques sont chiffrées et protégées contre les attaques malveillantes.

## Liste des solutions logicielles

* ### Identification des logiciel serveurs POP ou IMAP : [1]
  - **Dovecot** son but premier est d’assurer la sécurité. Il prend en charge l’IPv6 et se décrit comme facilement administrable et modulable. [2]
  - **Cyrus IMAP**, il est principalement destiné à la gestion d’un grand nombre de comptes de courrier électroniques. [3]
  - **Mercury**, il est très facile à installer et peut être configuré en moins d’une minute. Cependant, sa principale lacune est qu’il est recommandé de l’exécuter sur des serveurs Windows XP. Dans notre cas, nous ne le retiendrons pas comme candidat. [4]

* ### Tableau de comparaison des logiciel serveur POP ou IMAP : [1]

Logiciel|Linux|Windows|Mac OS X|POP|IMAP|IPv6|SSL
----------|-------------|------------------|------------------|------------------|------------------|------------------|------------------
Dovecot | Oui | Non | Non | Oui | Oui | Oui| Oui
Cyrus| Oui | Non | Oui | Oui | Oui | Oui | Oui | Oui
Mercury | Non | Oui | Non | Oui | Oui | Non | Oui

* ### Identification des logiciel serveurs SMTP : [1]
  - **Sendmail** est un logiciel très flexible, mais il est souvent critiqué pour sa lenteur, sa complexité et sa maintenance compliqué. [5]
  - **Exim**, il ne met pas les courriels en attente, ce qui peut entrainer un temps de traitement très long pour certains courriels. [6]
  - **PostFix**, il a été conçu comme une alternative à SendMail, mais il est plus simple à administrer et plus sécurisé. [7]
  - **Qmail**, il est similaire à Exim ou PostFix, mais il possède des commandes simples en respectant la règle du KISS, ce qui le rend efficace. De plus, il a été conçu pour être très sécurisé. [8]

* ### Tableau de comparaison des logiciel serveur SMTP : [1]

Logiciel|Linux|Windows|Mac OS X|SSL|Sauvegarde|Base de données
----------|-------------|------------------|------------------|------------------|------------------|------------------
SendMail| Oui | Oui| Non | Oui | Non | Non
Exim | Oui | Non | Non | Oui | Non | Oui | Non
PostFix | Oui | Non| Oui | Oui | Non | Oui
Qmail | Oui | Non| Non | Oui | Non | Non

* ### Choix du logiciel répondant au besoin client :
    * **_Les logiciels POP/IMAP :_**

        La consultation des courriels avec Mercury peut poser des problèmes car il ne peut pas être utilisé sous Linux. C'est pourquoi cette solution a 
        été 
        directement écartée, ne laissant plus que Cyrus IMAP et Dovecot comme options envisageables.

        **_Avantages de Cyrus IMAP :_** [3]
        * Son design de base de données offre une grande efficacité, évolutivité et facilité d'administration
        * Il permet la connexion à plusieurs boîtes mails différentes 
        * La gestion des permissions d'accès aux boîtes mails

        **_Inconvénient de Cyrus IMAP :_**
        * Il peut être difficile à comprendre

       **_Avantages de Dovecot :_** [9]
       * Faible maintenance une fois déployé
       * Faible utilisation de ressources
       * Ses outils de migration pour les boîtes mails
       * Facile à configurer
       * Utilisation répandue, ce qui en facilite le support

    Nous choisirons donc Dovecot, car il présente un avantage supplémentaire pour l'entreprise en raison de sa faible consommation de ressources. De 
    plus, la 
    popularité de Dovecot par rapport à Cyrus IMAP garantit une détection rapide et une résolution efficace des vulnérabilités. Il est même possible 
    de 
    migrer d'un serveur de messagerie existant vers le nouveau serveur en utilisant les outils de migration de Dovecot.

    * **_Les logiciels SMTP :_**

         Puisque la lenteur est un défaut connu, Exim et Sendmail sont exclus de la liste des logiciels possibles pour la gestion des mails. Ainsi, seuls 
         qmail et Postfix seront retenu.

       **_Avantages de Postfix :_** [10]
       * Efficace et rapide avec une utilisation optimale des ressources
       * Une documentation de qualité incluant des exemples pratiques
       * Un développement actif avec des mises à jour régulières tous les 2 à 3 mois
       * La configuration est facilement compréhensible par les utilisateurs

       **_Désavantages de Postfix :_**
       * La configuration de Postfix est très complexe et peut prendre beaucoup de temps

       **_Avantages de qmail :_** [10]
       * Qmail a été conçu avec une priorité sur la sécurité
       * La gestion parallèle des mails permet d'augmenter la vitesse de traitement
       * La configuration est simple à mettre en place

       **_Désavantages de qmail :_**
       * L'installation de qmail peut être difficile car le package est parfois difficile à trouver sur certaines distributions Linux qui ne sont plus 
         maintenues par son développeur original. Depuis, il est dans le domaine public
       * Pas de support pour l'IPv6

    En prenant en compte cette liste d'avantages/désavantages, il semble que Postfix soit une option plus intéressante que qmail pour l'entreprise. Tout d'abord, Postfix est plus efficace dans la gestion de ses ressources, ce qui est en accord avec les valeurs de développement durable de l'entreprise.

    De plus, le fait que qmail ne puisse pas utiliser l'IPv6 est un inconvénient majeur pour une potentielle migration vers ce protocole.

    Bien que la configuration de Postfix soit difficile, la documentation complète et la popularité du logiciel assurent un grand nombre de ressources en ligne pour aider à sa configuration.

## Synthèse de la solution finale et de son architecture : Description de l'ensemble et identification des éléments importants de la configuration.

Woodytoys utilisera deux conteneurs pour son service mail, l'un pour gérer et envoyer les mails via SMTP, et l'autre pour la consultation via POP ou IMAP.

Pour la consultation des mails, Woodytoys utilisera le serveur logiciel Dovecot, qui offre des outils de migration des boîtes mails, une configuration simple, une grande popularité et une faible consommation de ressources.

Pour la gestion des mails, Woodytoys utilisera le serveur logiciel Postfix en raison de sa popularité, de ses mises à jour fréquentes, de son support pour IPv6, ainsi que de sa faible consommation de ressources, ce qui correspond à l'engagement de l'entreprise en matière de développement durable.

### Les étapes de configuration : 

Dovecot :

* limiter la taille des mails
* Configurer l'authentification
* Limiter les interfaces d'écoute
* Activer le chiffrement SSL
* Autoriser les ports sur le pare-feu

Postfix : 
* Modifier les ports pour permettre le trafic sortant
* Définir les adresses de redirection (email forwarding)
* Autoriser le pare-feu avec les ports nécessaires 

## Bibliographie 
* [1] Wikipédia, [Liste de serveurs de mail](https://fr.wikipedia.org/wiki/Liste_de_serveurs_de_mail#Comparaison_des_serveurs_de_courrier), version du 17 mai 2020, consulté le 06/03/2023
* [2] Wikipédia, [Dovecot](https://fr.wikipedia.org/wiki/Dovecot), version du 26 janvier 2021, consulté le 06/03/2023
* [3] Wikipédia, [Cyrus IMAP server](https://en.wikipedia.org/wiki/Cyrus_IMAP_server), version du 10 novembre 2022, consulté le 06/03/2023
* [4] Wikipédia, [Mercury Mail Transport System](https://en.wikipedia.org/wiki/Mercury_Mail_Transport_System), version du 4 novembre 2022, consulté le 06/03/2023
* [5] Wikipédia, [Sendmail](https://fr.wikipedia.org/wiki/Sendmail), version du 1 janvier 2022, consulté le 06/03/2023
* [6] Wikipédia, [Exim](https://fr.wikipedia.org/wiki/Exim), version du 9 avril 2022, consulté le 06/03/2023
* [7] Wikipédia, [Postfix](https://fr.wikipedia.org/wiki/Postfix), version du 22 avril 2022, consulté le 06/03/2023
* [8] Wikipédia, [qmail](https://fr.wikipedia.org/wiki/Qmail), version du 20 février 2023, consulté le 06/03/2023
* [9] stackoverflow, [Difference between Dovecot and Cyrus](https://stackoverflow.com/questions/19130421/differences-between-dovecot-and-cyrus), version du 02 octobre 2013, consulté le 06/03/2023
* [10] StackExchange, [Do you use postfix or qmail and why](https://serverfault.com/questions/126951/do-you-use-postfix-or-qmail-and-why), version du 15 juillet 2015, consulté le 06/03/2023 