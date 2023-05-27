## USER 1 et 2

User 1 et User 2 sont nos deux conteneurs employés qui vont nous permettre de tester les différents services et ainsi s'assurer que ceux ci fonctionnent correctement. Ils ont composés de deux fichiers : Dockerfile et .muttrc.

### Dockerfile

- Voici à quoi ressemble la configuration du Dockerfile : 

```
FROM ubuntu:latest
MAINTAINER 2TL1-1

RUN apt update -y
RUN apt install net-tools -y
RUN apt install nano -y
RUN apt install iputils-ping -y
RUN apt install traceroute -y
RUN apt install dnsutils -y
RUN apt install links -y
RUN apt install tcpdump -y
RUN apt install mutt -y

RUN adduser arthur && echo "arthur:arthur" | chpasswd

COPY .muttrc /home/arthur/.muttrc
USER arthur
```

- Explications : 

   - FROM : Elle spécifie l'image de base à partir de laquelle la nouvelle image sera créée. Dans notre cas, l'image ubuntu:latest est utilisée en tant que base pour créer une nouvelle image
   - MAINTAINER : Elle permet de définir le nom et l'adresse e-mail du mainteneur de l'image Docker. Dans ce cas, "2TL1-1" est le nom du mainteneur.
   - RUN apt : Installation de plusieurs outils tels que « net-tools », « nano », « iputils-ping », « traceroute », « dnsutils », « links », « tcpdump » et « mutt ». Ajout du user mail.
   - ENTRYPOINT : Elle spécifie une commande qui sera exécutée lorsque le conteneur sera lancé. Ici, tail est défini comme commande d'entrée.
   - CMD : Ici, l'argument -f /dev/null est utilisé pour garder le conteneur actif sans rien faire.
   - COPY : Copier le fichier .muttrc à l'endroit dédié pour pouvoir se connecter à mutt.
   - USER : permet de passer en super utilisateur.

### .muttrc

Voici à quoi ressemble la configuration de notre fichier .muttrc

```
set from="arthur@woodytoys.lab"
set ssl_starttls=no
set ssl_force_tls=no
set smtp_url = "smtp://mail.woodytoys.lab:25"
# Imap settings
set spoolfile="imap://arthur@mail.woodytoys.lab/"
set imap_user = "arthur@woodytoys.lab"
set imap_pass = "arthur"
set folder = "imap://arthur@mail.woodytoys.lab/"
set editor = "nano"
```

- Explications : 

   - Le fichier .muttrc permet la création d'un user mail avec son compte et son mot de passse via les paramètres SMTP et IMAP. On peut éditer ce fichier via la commande nano  


### Lancement du conteneur

- Étapes 

1. Construire l'image : <docker build -t "userX" .>

2. Construire le conteneur : <docker run -d --name userX userX>

3. Lancez le conteneur : <docker exec -it userX /bin/bash> 

- Remarque : 

Étant donné que nous utilisons un docker-compose, toutes les étapes de construction et de lancement sont largement simplifiées. Du coup ça donne ; 

1. Construire le docker-compose : <docker-compose build>

2. Lancer le docker-compose : <docker-compose up -d>

3. Vérification : Docker Desktop

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114411228/e090718e-9629-44ef-b1e1-98c25a6c412f)

### Test de fonctionnement

- Via la commande "ifconfig" : 

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114411228/b3b10153-3434-4da8-8c81-d06248e863d8)
