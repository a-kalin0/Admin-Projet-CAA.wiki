## SOA Publique

- Pour le soa publique, il y a 3 fichiers de configuration : [Dockerfile](https://github.com/a-kalin0/Admin-Projet-CAA/wiki/SOA-PUBLIQUE#dockerfile), [named.conf](https://github.com/a-kalin0/Admin-Projet-CAA/wiki/SOA-PUBLIQUE#namedconf) et [woodytoys.public.forward](https://github.com/a-kalin0/Admin-Projet-CAA/wiki/SOA-PUBLIQUE#woodytoyspublicforward). 

***

### Dockerfile

```
FROM ubuntu/bind9:latest

MAINTAINER groupe1

RUN mkdir -p /var/log/named
RUN apt update -y
RUN apt install net-tools -y
RUN apt install nano -y
RUN apt install iputils-ping -y
RUN apt install traceroute -y
RUN apt install dnsutils -y
RUN apt install traceroute -y
RUN apt install links -y
RUN apt install tcpdump -y

COPY named.conf /etc/bind/
COPY woodytoys.public.forward /etc/bind/

EXPOSE 53/tcp/udp

CMD ["mkdir", "-p", "/var/log/named/"]
CMD ["named"]
```

***

### Named.conf

```
$ORIGIN l1-1.ephec-ti.be.
$TTL 86400
@     IN     SOA    ns.l1-1.ephec-ti.be.     hostmaster.l1-1.ephec-ti.be. (
                    2001062501 ; serial
                    21600      ; refresh after 6 hours
                    3600       ; retry after 1 hour
                    604800     ; expire after 1 week
                    86400 )    ; minimum TTL of 1 day

      IN     NS     ns.l1-1.ephec-ti.be.

      IN     MX     10    mail.l1-1.ephec-ti.be.

ns             IN     A       172.174.249.238
www            IN     A       172.174.249.238
b2b            IN     A       172.174.249.238
```

***

### Woodytoys.public.forward

```
$ORIGIN l1-1.ephec-ti.be.
$TTL 86400
@     IN     SOA    ns.l1-1.ephec-ti.be.     hostmaster.l1-1.ephec-ti.be. (
                    2001062501 ; serial
                    21600      ; refresh after 6 hours
                    3600       ; retry after 1 hour
                    604800     ; expire after 1 week
                    86400 )    ; minimum TTL of 1 day

      IN     NS     ns.l1-1.ephec-ti.be.

      IN     MX     10    mail.l1-1.ephec-ti.be.

ns             IN     A       193.70.112.34
www            IN     A       193.70.112.34
b2b            IN     A       193.70.112.34
mail           IN     A       193.70.112.34
_B76F4D3B88EBB07671D699FC8764CEE7.l1-1.ephec-ti.be.      3600           IN     CNAME       52748A421BF27A796A931F3B000758A3.3E59AB3170B9EE42CD0D4C3F706037AA.2817a45839b0595.comodoca.com.
```

***

### Lancement du conteneur 

Voir : [DOCKER-COMPOSE](https://github.com/a-kalin0/Admin-Projet-CAA/wiki/DOCKER-COMPOSE)

***

### Test de fonctionnement 

- Avec un ping : ```ping mail.l1-1.ephec-ti.be```

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114411228/5df29ae6-4909-4a62-9e88-4f648b8bced2)

- Avec un dig : ```dig @193.70.112.34 ns.l1-1.ephec-ti.be```

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114411228/f707196a-0780-4400-ba50-02f2490add4a)

*** 

### Maintenance SOA 