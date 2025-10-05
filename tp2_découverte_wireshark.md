# TP2 : Découverte de Wireshark

---

## 3. Découverte de Wireshark

**Interfaces disponibles**

<img alt="image" src="https://github.com/user-attachments/assets/daaffc95-69e5-4440-90ec-ebd297775a5b" />

**Délimitation de l'interface**

<img alt="image" src="https://github.com/user-attachments/assets/87f8b768-1310-40ba-8626-94811fe8d809" />

1. La liste des paquets ;

2. Le détail du paquet sélectionné ;

3. Les octets composant le paquet sélectionné.

**Analyse d'un premier paquet**

<img alt="image" src="https://github.com/user-attachments/assets/fec6d135-8c6b-47e8-b1aa-674bd6c2aa11" />

1. Adresse IP souce → `192.168.178.149` ;

2. Adresse IP destination → `169.150.218.90` ;

3. Adresse MAC source → `40:74:e0:29:da:c9` ;

4. Adresse MAC destination → `44:4e:6d:45:ae:b2`.

---

## 5. Filtres

Capture de tous les paquets ARP :

```
arp
```

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-01-14-48-30-image.png)



Capture de tous les paquets IP :

```
ip
```

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-01-14-49-09-image.png)



Recherche de paquets IPv6 :

```
ipv6
```

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-01-14-51-11-image.png)



Filtrage des paquets IP sans TCP :

```
ip and not tcp
```

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-01-14-53-44-image.png)



Filtrage des messages DNS véhiculés dans des datagrammes UDP :

```
udp.port == 53 and dns
```

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-01-14-55-11-image.png)



Filtrage des paquets envoyés depuis ma machine (adresse IP `172.16.42.20/24`) :

```
ip.src == 172.16.42.20 ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-01-14-59-37-image.png)
```

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-01-14-59-45-image.png)



Segments TCP dont le port de destination est le `80/http` :

```
tcp.dstport == 80
```

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-01-15-01-08-image.png)



Affichage de tous les paquets résultant d'un ping (icmp) :

```
icmp.type == 8
```

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-01-15-03-13-image.png)

---

## 6. Mise en pratique

1. On est en couche 2. Les appareils communiquent via leurs adresses MAC au lieu d'adresses IP. Il sagit d'une requête ARP suivie d'une réponse.

2.  

**Trame 1**

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-01-15-11-01-image.png)

**Trame 2**

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-01-15-13-29-image.png)

3. /

4. /
