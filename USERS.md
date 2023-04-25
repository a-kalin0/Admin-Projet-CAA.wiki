## USER 1 et 2

User 1 et User 2 sont nos deux conteneurs employés qui vont nous permettre de tester les différents services et ainsi s'assurer que ceux ci fonctionnent correctement. 

### Dockerfile

- Voici à quoi ressemble la configuration du Dockerfile : 

![image](https://user-images.githubusercontent.com/114411228/233777194-2baf1f75-38fb-41d7-8a26-65cd475a6809.png)

- Explication : 

   - FROM : 
   - MAINTAINER : 
   - RUN apt : 
   - ENTRYPOINT
   - CMD  

### Lancement du conteneur

- Étapes 

1. Construire l'image : <docker build -t "userX">

2. Construire le conteneur : <docker run -d --name userX userX>

3. Lancez le conteneur : <docker exec -it userX /bin/bash> 

- Remarque : 

Étant donné que nous utilisons un docker-compose, toutes les étapes de construction et de lancement sont largement simplifiées. Du coup ça donne ; 

1. Construire le docker-compose : <docker-compose build>

2. Lancer le docker-compose : <docker-compose up -d>

3. Vérification : Docker Desktop


==> Commandes + images

### Test de fonctionnement

==> Commandes + images

- Via la commande "ifconfig" : 
