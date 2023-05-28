## Cloud

Pour le cloud, nous somme partis sur un VPS d'OVH CLOUD. Il nous permet d'héberger notre partie intranet et publique.

==> Image du VPS

Pour se connecter au cloud, il faut se connecter en SSH depuis un terminal en tapant cette commande : 

```
ssh ubuntu@193.70.112.34
<mot de passe>
```

On peut tester notre réseaux : 

Le web et la base de données avec la commande : ```links "http://www.woodytoys.lab/index.php"```.

==> Image

Un ping vers une zone interne avec : ```ping www.woodytoys.lab```.

==> Image 

Un dig de cette zone avec : ```dig @172.20.1.2 www.woodytoys.lab```

==> Image

Un envoi de mail avec mutt

==> Image


### Maintenance

Pour la maintenance et le troubleshooting, il faut regarder les journaux et logs de la VM AZURE.