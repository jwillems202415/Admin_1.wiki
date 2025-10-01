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

<img width="2050" height="1286" alt="image" src="https://github.com/user-attachments/assets/2139c0d5-ccb0-4e32-9bff-deb353d20c7a" />



Capture de tous les paquets IP :

```
ip
```

<img width="2050" height="1286" alt="image" src="https://github.com/user-attachments/assets/81726821-5dcc-4901-9865-622e284baf52" />



Recherche de paquets IPv6 :

```
ipv6
```

<img width="2050" height="1286" alt="image" src="https://github.com/user-attachments/assets/ba0e6b4b-157a-4e69-b730-7926f64da939" />



Filtrage des paquets IP sans TCP :

```
ip and not tcp
```

<img width="2050" height="1286" alt="image" src="https://github.com/user-attachments/assets/61c78fb2-91e1-4e24-a3be-ade0d9d27979" />



Filtrage des messages DNS véhiculés dans des datagrammes UDP :

```
udp.port == 53 and dns
```

<img width="2050" height="1286" alt="image" src="https://github.com/user-attachments/assets/3c7a459e-4a21-4fb7-906a-a31e7f07f7f6" />



Filtrage des paquets envoyés depuis ma machine (adresse IP `172.16.42.20/24`) :

```
ip.src == 172.16.42.20
```

<img width="2050" height="1286" alt="image" src="https://github.com/user-attachments/assets/c03feeb8-e298-47fd-97a2-8b84c3cddcd6" />



Segments TCP dont le port de destination est le `80/http` :

```
tcp.dstport == 80
```

<img width="2050" height="1286" alt="image" src="https://github.com/user-attachments/assets/e59c0567-f8ed-4392-a3e7-e0aa050d21b0" />



Affichage de tous les paquets résultant d'un ping (icmp) :

```
icmp.type == 8
```

<img width="2050" height="1286" alt="image" src="https://github.com/user-attachments/assets/80697be8-42f6-42a2-801b-77599bc1bd75" />

---

## 6. Mise en pratique

1. On est en couche 2. Les appareils communiquent via leurs adresses MAC au lieu d'adresses IP. Il sagit d'une requête ARP suivie d'une réponse.

2.  

**Trame 1**

<img width="2050" height="1286" alt="image" src="https://github.com/user-attachments/assets/019954c3-80df-4c9c-be22-6ae2a68113e2" />

**Trame 2**

<img width="2050" height="1286" alt="image" src="https://github.com/user-attachments/assets/322d143b-abce-4e7e-9d16-1a00e98d6c43" />

3. /

4. /
