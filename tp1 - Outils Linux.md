# TP1 : Outils Linux

## 1. Introduction au Shell Linux

### 1.1 RTFM

Aﬃcher la liste des ﬁchiers dans un répertoire, y compris ceux qui commencent par un point (ﬁchiers cachés) :

```bash
ls -a
```

Trouver le propriétaire d’un ﬁchier :

```bash
ls -l
```

`touch` sert à l création de fichiers :

```bash
touch path/to/file1 path/to/file2 ...
```

`grep` permet de trouver des pattern dans des fichiers :

```bash
grep "search_pattern" path/to/file
```

### 1.2 Manipulations de fichiers

#### 1.2.1. Création et édition de fichiers

```bash
cd ~

touch text_1.txt text_2.txt

echo "Lorem ipsum dolor sit amet,
consectetur adipiscing elit,
sed do eiusmod tempor incididunt ut labore et dolore magna aliqua." > text_1.txt


echo "Lorem ipsum dolor sit amet,
consectetur adipiscing elit,
sed do eiusmod tempor incididunt ut labore et dolore magna aliqua." > text_2.txt
```

Afficher les deux dernières lignes du fichier :

```bash
tail -n 2 text_1.txt
```

Afficier les lignes du fichier contenant `dolor` :

```bash
grep "dolor" text_1.txt
```

Aﬃcher, parmi les deux dernières lignes du ﬁchiers, celles qui contiennent `labor` :

```bash
tail -n 2 text_1.txt | grep "labor"
```

#### 1.2.2. Propriétaires, groupes et droits d’éditions

Ajouter un utilisateur `toto` :

```bash
sudo adduser toto
```

Créer un nouveau groupe `newbies` :

```bash
sudo groupadd newbies
```

Attribuer `toto` au groupe `newbies` :

```bash
sudo usermod -aG newbies toto
```

Changement de propriétaire d'un fichier :

```bash
sudo chown toto text_1.txt
```

Changement de groupe d'un fichier :

```bash
sudo chgrp newbies text_2.txt
```

Changement de permissions :

```bash
chmod 420 text_1.txt
```

La commande `umask` permet de gérer les autorisations de lecture/écriture/exécution qui sont masquées (c'est-à-dire restreintes) pour les fichiers nouvellement créés par l'utilisateur.

## 2. Les processus

`ps` sans paramètre affiche les processus associés au terminal courant et l’utilisateur courant.

`kill` envoie un signal à un processus pour contrôler son comportement. On l'utilise généralement pour mettre fin à un processus :

```bash
kill process_id
```

## 3. Installation de programmes

Installation de l'éditeur emacs :

```bash
sudo apt install emacs
```

`apt update` sert à mettre à jour les liste de packages disponibles du système.

Lister les programmes installés :

```bash
sudo apt list
```

On parle de repositories car ce sont des listes de tous les packages disponibles pour installation. C'est en quelque sorte un magasin (repository), et l'utilisateur va y faire ses courses en achetant (installant) des articles (packages).

## 4. Utilitaires réseaux

```bash
ip addr
```

Me donne :

```
❯ ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: enp0s31f6: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc fq_codel state DOWN group default qlen 1000
    link/ether 98:e7:43:77:eb:95 brd ff:ff:ff:ff:ff:ff
    altname enx98e74377eb95
3: wlp2s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether 40:74:e0:29:da:c9 brd ff:ff:ff:ff:ff:ff
    altname wlx4074e029dac9
    inet 192.168.178.149/24 brd 192.168.178.255 scope global dynamic noprefixroute wlp2s0
       valid_lft 860368sec preferred_lft 860368sec
    inet6 2a02:a03f:c9c6:dc00:d918:f925:d8fb:824/64 scope global temporary dynamic 
       valid_lft 7170sec preferred_lft 3570sec
    inet6 2a02:a03f:c9c6:dc00:557f:68c:fe9:14cb/64 scope global dynamic mngtmpaddr noprefixroute 
       valid_lft 7170sec preferred_lft 3570sec
    inet6 fd04:815f:5314:0:15b5:6b48:4402:17af/64 scope global temporary dynamic 
       valid_lft 7170sec preferred_lft 3570sec
    inet6 fd04:815f:5314:0:1fb0:ed93:ba44:8234/64 scope global dynamic mngtmpaddr noprefixroute 
       valid_lft 7170sec preferred_lft 3570sec
    inet6 fe80::87a3:2901:6178:47be/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
4: virbr0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default qlen 1000
    link/ether 52:54:00:8e:80:51 brd ff:ff:ff:ff:ff:ff
    inet 192.168.122.1/24 brd 192.168.122.255 scope global virbr0
       valid_lft forever preferred_lft forever
5: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default 
    link/ether b2:5c:73:6b:4c:08 brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever
23: proton0: <POINTOPOINT,NOARP,UP,LOWER_UP> mtu 1420 qdisc noqueue state UNKNOWN group default qlen 1000
    link/none 
    inet 10.2.0.2/32 scope global noprefixroute proton0
       valid_lft forever preferred_lft forever
    inet6 2a07:b944::2:2/128 scope global noprefixroute 
       valid_lft forever preferred_lft forever
    inet6 fe80::9c03:10c3:3b0e:5735/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
```

On y voit les interfaces ainsi qu'une multitude d'informations les concernant.

`ping` sert à tester de la connectivité. Il utilise le protocole ICMP. Il envoie un paquet à une machine cible et exige une réponse de cette dernière pour indiquer que la connexion fonctionne :

```bash
ping host
```

ARP est un protocole permettant de lier une adresse MAC à une adresse IP. Ça permet à une machine souhaitant en joindre une autre à une adresse IP donnée de connaître son adresse physique.

`route` permet quant à elle de consulter les routes connues :

```bash
route -n
```

`traceroute` permet de tracer la route exacte que prennent des paquets vers une machine donnée en indiquant exactement où les paquets sont transités par des intermédiaires.

`netstat` est un outil permettant de visualiser les sockets d'un système (quels ports sont ouverts etc.) ainsi qu'une panoplie d'informations supplémentaires.

## 5. Connexion à distance et transfert de fichiers

Connexion à une machine distante :

```bash
ssh user@host
```

Elle apport au-delà de telnet une connexion chiffrée, donc sécurisée.

## 6. Fichiers de configurations Linux

- `/etc/hosts` → Utilisé beaucoup autrefois lorsque le DNS n'existait pas. Il permettait la résolution de noms ;

- `/etc/resolv.conf` → Contient toutes des informations relatives à la résolution de noms (DNS). Où s'adresser pour résoudre des noms etc ;

- `/etc/passwd` → Contient les permissions de différents éléments ;

- `/etc/shadow` → Contient des informations sur le mot de passe user ;

- `/etc/group` → Définit les groupes parmi lesquels les différents utilisateurs font partie ;

- `/etc/sudoers` → Définit des actions qui peuvent ou non être faites par les utilisateurs.

## 7. Les logs

Note : Les fichiers de logs peuvent être différents sur une distribution utilisant `systemd`.

## 8. Gestion des services (facultatif)

Activation du service ssh :

```bash
sudo systemctl enable ssh
```

Lister tous les services sur un système :

```bash
systemctl status
```

? Pas compris ce qu'est un target en systemd.

Afficher les services démarrés dans le target graphical :

```bash
systemctl list-dependencies graphical.target

```
