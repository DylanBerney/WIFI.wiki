# Introduction :
## Contenu
![Contenu](assets/Contenu.png)


## Infrastructure :

![Schema](assets/Schema.png)
## Evaluation :
POC des labos (20%)
POC du Projet Wifi (40%)
Examen théorique (40%)

# Premier Labo :
## Documents :
### Directive Premier LABO :
[Directive-Labo1.pdf](https://github.com/DylanBerney/WIFI/tree/main/Labo%201/Directives)

### Config Microtik :
[Config-Mikrotik.pdf](https://github.com/DylanBerney/WIFI/tree/main/Labo%201/Config%20physique%20mikrotik)

Bridge : CPNV
- IP : 10.229.32.13
- Masque : 255.255.240.0 

Bridge : WIFI
- IP : 192.168.7.20
- Masque : 255.255.255.0 

## Implémentation :
### DHCP
Ajouter et configurer le rôle DHCP dans le gestionnaire de serveur à partir du client Windows. Créer par la suite une étendue dans le DHCP avec les configurations suivante :
- Nom : WIFI
- Adresse de début : 192.168.13.100
- Adresse de fin : 192.168.13.120
- Masque de sous-réseau : 255.255.255.0
- Passerelle par défaut : 192.168.13.1
- Domaine parent : Secu01.loc



