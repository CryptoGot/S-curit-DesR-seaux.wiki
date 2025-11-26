# DHCP Flooding
# Introduction

Dans ce TP, on va découvrir une attaque réseau appelée **DHCP Flooding**, ainsi que les différentes **contre-mesures** pour s’en protéger.

## C’est quoi le DHCP Flooding ?

Le DHCP Flooding, c’est une attaque qui consiste à **bombarder le serveur DHCP avec beaucoup de fausses demandes d’adresses IP**.  
Le but est de **remplir entièrement la liste des adresses disponibles**, pour que **les vrais utilisateurs ne puissent plus obtenir d’IP**.

Une fois le serveur DHCP saturé, **l’attaquant peut alors installer son propre serveur DHCP pirate** et fournir **de mauvaises informations réseau** (passerelle, DNS, IP), pour **rediriger ou intercepter le trafic**.


## Objectifs du TP

On va réaliser ce TP en plusieurs étapes pour bien comprendre le fonctionnement :

1. **Construction du réseau**  
   Création de la topologie avec les PC, routeur DHCP, switch, attaquant.

2. **Configuration du réseau**  
   Activation du service DHCP sur le routeur, vérification des interfaces et des pools d’adresses.

3. **Test du fonctionnement normal**  
   Vérification de la connectivité, attribution normale des adresses IP, ping entre les machines.

4. **Réalisation de l’attaque et contre-mesures**  
   Lancement d’une attaque DHCP Starvation avec Yersinia, observation des effets, puis mise en place de protections (DHCP Snooping, Port Security, etc.).

## But du TP

À la fin, on doit être capable de :

- Comprendre comment fonctionne le protocole DHCP  
- Réaliser une attaque DHCP Flooding  
- Observer les conséquences sur le réseau  
- Mettre en place des solutions pour se protéger  

## 1.Construction du réseau
Comme dans la documentation, nous allons mettre en place un réseau qui simule une attaque DHCP Flooding.  
Pour cela, on utilise le matériel suivant :
- un accès Internet,
- un routeur principal (serveur DHCP),
- un routeur pirate (DHCP rogue),
- un switch,
- deux PC : 
  - un PC victime (client légitime),
  - un PC attaquant (malveillant).

Voici le schéma du réseau utilisé :
<img width="891" height="403" alt="image" src="https://github.com/user-attachments/assets/c452e3f7-c4a3-47c8-8974-66ef419b40a5" />  
Ce schéma nous sert de référence pour brancher correctement les machines entre elles.  
Chaque lien correspond à une interface (E0/0, E0/1, E3/3, etc.), et il est important de respecter ces connexions pour que la simulation fonctionne correctement.

## 2.Configuration du réseau
Nous allons maintenant nous plonger dans la configuration du réseau.
### RT1
```
---Configuration de base

enable
conf t
hostname RT-01
ip domain name formation.lab

line console 0
  logging synchonous
  exit

int E0/1
  description WAN
  ip add dhcp
  ip nat outside
  no shut
  exit

int E0/0
 description LAN
 ip add 10.1.0.254 255.255.255.0
 ip nat inside
 no shut
 exit

ip access-list standard ACL_NAT
 permit 10.1.0.0 0.0.0.255
 exit

ip nat inside source list ACL_NAT interface f0/1 overload

end
write memory

--- configuration tp

en
conf t
ip dhcp pool POOL_LAN
 network 10.1.0.0 255.255.255.0
 dns-server 1.1.1.1
 default-router 10.1.0.254
 exit

ip dhcp excluded-address 10.1.0.1 10.1.0.50
ip dhcp excluded-address 10.1.0.100 10.1.0.254

end
write memory

```
### SW1
```
en
conf t
hostname SW-01
ip domain name formation.lab

line console 0
 logging synchronous
 exit

int vlan 1
 ip address 10.1.0.241 255.255.255.0
 no shut
 exit

ip default-gateway 10.1.0.254

end
write memory
```

### IT-01
si vous êtes en Ubuntu-vnc allez dans la console du pc
```
sudo nano /etc/network/interfaces

auto eth0
iface eth0 inet static
    address 10.1.0.1
    netmask 255.255.255.0
    gateway 10.1.0.254
    up echo nameserver 1.1.1.1 >> /etc/resolv.conf
```

### RED-01
si vous êtes en Ubuntu-vnc allez dans la console du pc
```
sudo nano /etc/network/interfaces


auto eth0
iface eth0 inet static
    address 10.1.0.100
    netmask 255.255.255.0
    gateway 10.1.0.254
    up echo nameserver 1.1.1.1 > /etc/resolv.conf
```