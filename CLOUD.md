## Cloud

Pour le cloud, nous somme partis sur une machine virtuelle de Microsoft Azur.

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114412816/410bc3ff-e22e-4efd-b4fb-e5059a0c9476)

Pour se connecter au cloud, il faut se connecter en SSH depuis un terminal en tapant cette commande : 

```
ssh -i <clef privée> azureuser@172.174.249.238
```

On peut tester notre réseaux : 

Le web et la base de données avec la commande links "http://www.woodytoys.lab/index.php"

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114412816/ec971a82-326e-4c75-9c26-ad9c17abc9cb)

Un ping vers www.woodytoys.lab

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114412816/a6979852-3c1d-4d91-bff2-31c33b376b38)

Un dig avec dig @172.20.1.2 www.woodytoys.lab

![image](https://github.com/a-kalin0/Admin-Projet-CAA/assets/114412816/10801d0a-c6d1-4f97-a51b-848c4295597d)


### Maintenance

Pour la maintenance et le troubleshooting, il faut regarder les journaux et logs de la VM AZURE.