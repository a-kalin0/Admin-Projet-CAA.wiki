## Pour un conteneur seul

1. Construire l'image : ```docker build -t "userX" .```

2. Construire le conteneur : ```docker run -d --name userX userX```

3. Lancez le conteneur : ```docker exec -it userX /bin/bash```

## Docker-Compose

Étant donné que nous utilisons un docker-compose, toutes les étapes de construction et de lancement sont largement simplifiées. Du coup ça donne ; 

1. Construire le docker-compose : ```docker-compose build```

2. Lancer le docker-compose : ```docker-compose up -d```

3. Vérification : 

   - Docker Desktop

   ![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114411228/e090718e-9629-44ef-b1e1-98c25a6c412f)

   - VPS OVH CLOUD

   ![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114411228/242e51c2-dcb9-4eb0-a82f-2b1b720809ae)
