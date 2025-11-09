# TP6 : Configuration du DHCP et de la résolution DNS dans GNS3

> Note : Ce symbole « 🐱 » signifie que l'outil d'intelligence artificielle générative « Le Chat » (de Mistral AI) a été sollicité. https://chat.mistral.ai/

## 2. Démarrage et observation du réseau GNS3

### Observation du réseau

#### a. Relevé des adresses IP

Sur Linux, on peut rapidement vérifier si une machine a une adresse IP avec la commande

```shell
ip addr
```

En faisant ladite commande sur tous les clients et serveurs du réseau, on remarque rapidement que les serveurs ont tous des adresses IP, reprises ci-dessous :

| Hôte     | Adresse IP        |
| -------- | ----------------- |
| dhcp     | `192.168.0.1 /24` |
| resolver | `192.168.0.2 /24` |
| soa      | `192.168.0.3 /24` |
| www      | `192.168.0.4 /24` |
| mail     | `192.168.0.5 /24` |

Les clients n'ont quant à eux pas encore d'adresses IP.

Le routeur a également une adresse IP sur son interface connectée au réseau, à savoir `192.168.0.254 /24`

#### b. Vérification de la connectivité

En allant sur un des serveurs (par exemple soa) et en effectuant la commande

```shell
ping -c4 1.1.1.1
```

on constate que la connexion internet fonctionne.

> Note pour les gens ouvrant le labo sur leur propre instance de GNS3 (soit sur leur machine) plutôt que via la VM fournie → Vous devez remplacer le nuage représentant internet par un autre nœud : NAT
> 
> <img alt="image" src="https://github.com/user-attachments/assets/4eb25e97-c9c9-42ba-97c5-a99f8c5515a6" />


#### c. Test de la résolution DNS

Non, la résolution DNS ne fonctionne pas, même depuis l'un des serveurs ayant une adresse IP.

Contenu du nouveau fichier `/etc/dhcp/dhcpd.conf` sur la machine *dhcp* :

```
authoritative;
default-lease-time 7200;
max-lease-time 7200;
subnet 192.168.0.0 netmask 255.255.255.0 {
        option routers 192.168.0.254;
        option subnet-mask 255.255.255.0;
        range 192.168.0.10 192.168.0.100;
        option domain-name "woodytoys.lab";
}
```

🐱 A généré le tableau suivant :

| Ligne                                      | Explication                                                                                 |
| ------------------------------------------ | ------------------------------------------------------------------------------------------- |
| `authoritative;`                           | Le serveur DHCP est la source autoritaire pour le réseau local.                             |
| `default-lease-time 7200;`                 | Durée de bail par défaut pour les clients : 7200 secondes (2 heures).                       |
| `max-lease-time 7200;`                     | Durée de bail maximale pour les clients : 7200 secondes (2 heures).                         |
| `subnet 192.168.0.0 netmask 255.255.255.0` | Définit le sous-réseau et le masque de sous-réseau pour les baux DHCP.                      |
| `option routers 192.168.0.254;`            | Définit la passerelle par défaut pour les clients : 192.168.0.254.                          |
| `option subnet-mask 255.255.255.0;`        | Définit le masque de sous-réseau pour les clients : 255.255.255.0.                          |
| `range 192.168.0.10 192.168.0.100;`        | Définit la plage d’adresses IP disponibles pour les baux : de 192.168.0.10 à 192.168.0.100. |
| `option domain-name "woodytoys.lab";`      | Définit le nom de domaine local pour les clients : `woodytoys.lab`.                         |

Commande pour démarrer le service une fois le fichier édité :

```shell
dhcpd -cf /etc/dhcp/dhcpd.conf
```

✅ Le service a bien démarré :

<img alt="image" src="https://github.com/user-attachments/assets/d9e658a7-223a-4c79-8929-b65ddc88aa36" />

✅ Le service écoute sur le port n°962 :

<img alt="image" src="https://github.com/user-attachments/assets/c7cb58fc-6ae5-496b-b6bb-58bb8c5fa418" />

✅ Demande de bail DHCP effectuée sur le poste directeur :

```shell
dhclient -r
dhclient
```

✅ On constate que l'échange DORA a bien eu lieu :

<img alt="image" src="https://github.com/user-attachments/assets/9c3f1446-ae01-4d7f-ae1c-09aaf8d00567" />

✅ Le client directeur a bien reçu une adresse IP :

<img alt="image" src="https://github.com/user-attachments/assets/94c10dd6-10b2-4dc2-bac8-9bf47cd159ae" />

> Note : `ifconfig` est déprécié de nos jours. Privilégier `ip addr`.

✅ Le client parvient à joindre `8.8.8.8` :

<img alt="image" src="https://github.com/user-attachments/assets/b2b590a0-490d-408e-8540-38388191c429" />

## 4. Résolution DNS

### Configuration du résolveur

1. Le fichier `/etc/bind/named.conf` inclut effectivement trois fichiers dont voici les utilités : (🐱 A aidé pour décire l'utilité des différents fichiers)
   
   | Fichier                              | Utilité                                                                                                                                                                                                                                            |
   | ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
   | `/etc/bind/named.conf.options`       | Ce fichier contient des options de configuration globales pour le fonctionnement de Bind. Il permet de contrôler son comportement, sa sécurité et certains aspects réseau de celui-ci.                                                             |
   | `/etc/bind/named.conf.local`         | Celui-ci contiendrait la définition de zones DNS locales, donc finalement des zones « personnalisées ».                                                                                                                                            |
   | `/etc/bind/named.conf.default-zones` | Ce fichier-ci sert aussi à la définition de zones mais, contrairement à named.conf.local, il s'agit de zones « générales » (et non personnalisées), soit des zones plus universellement utilisées dans le DNS pour assurer son bon fonctionnement. |

2. Pour faire un backup du fichier `named.conf` et en créer un nouveau, cette commande le fera :
   
   ```shell
   cp named.conf named.conf.bak && > named.conf
   ```

> Fun fact : L'extension `.bak` est ajoutée à des copies que l'on fait d'un fichier pour indiquer qu'il s'agit d'une sauvegarde « au cas où ».

#### a. Configuration des options

Contenu du nouveau fichier `named.conf` sur la machine *resolver* après configuration des options :

```
options {
        directory "/var/cache/bind";
        allow-recursion { # Indique les adresses IP pour lesquelles vous acceptez la récursion.
                192.168.0.0/24;
                127.0.0.1/32;
        };
        // Configure the IPs to listen on here.
        listen-on { any; }; # Définit les interfaces sur lesquelles on accepte de répondre aux requêtes DNS.
        listen-on-v6 { none; };
        pid-file "/var/run/named/named.pid";
        allow-transfer { none; };
};
```

#### b. Configuration des zones

Contenu du nouveau fichier `named.conf` sur la machine *resolver* après configuration des options et zones :

```
# OPTIONS

options {
        directory "/var/cache/bind";
        allow-recursion {
                192.168.0.0/24;
                127.0.0.1/32;
        };
        // Configure the IPs to listen on here.
        listen-on { any; };
        listen-on-v6 { none; };
        pid-file "/var/run/named/named.pid";
        allow-transfer { none; };
};

# ZONES

zone "." IN {
        type hint;
        file "/usr/share/dns/root.hints";
};

zone "localhost" IN {
        type master;
        file "db.local";
        allow-update { none; };
        notify no;
};

zone "127.in-addr.arpa" IN {
        type master;
        file "db.127";
        allow-update { none; };
        notify no;
};
```

Et voici une description de chacune des entrées de zones que l'on vient de rajouter au fichier : (🐱 A aidé pour dresser ce tableau)

| Zone               | Correspondance                                                     | Rôle du serveur                                                                                                      |
| ------------------ | ------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------- |
| `.`                | Définit les serveurs racine DNS                                    | Le serveur DNS sait alors rediriger les requêtes DNS vers ces serveurs lorsqu'il ne sait pas y répondre de lui-même. |
| `localhost`        | Définit la zone locale du serveur                                  | Elle permettrait au serveur de répondre aux requêtes pour `localhost` avec l'adresse IP locale `127.0.0.1`.          |
| `127.in-addr.arpa` | Définit la zone de la résolution inverse pour l'adresse 127.0.0.1. | Ça permet au serveur de résoudre l'adresse `127.0.0.1` en `localhost`.                                               |

#### c. Logs

Contenu du fichier `named.conf` après la configuration des options, des zones et enfin de la journalisation (logs) :

```
# OPTIONS

options { 
        directory "/var/cache/bind";
        allow-recursion {
                192.168.0.0/24;
                127.0.0.1/32;
        };
        // Configure the IPs to listen on here.
        listen-on { any; };
        listen-on-v6 { none; };
        pid-file "/var/run/named/named.pid";
        allow-transfer { none; };
};

# ZONES

zone "." IN {
        type hint;
        file "/usr/share/dns/root.hints";
};

zone "localhost" IN {
        type master;
        file "db.local";
        allow-update { none; };
        notify no;
};

zone "127.in-addr.arpa" IN {
        type master;
        file "db.127";
        allow-update { none; };
        notify no;
};

# LOGS

logging {
        channel "misc" {
                file "/var/log/named/misc.log" versions 4 size 4m;
                print-time YES;
                print-severity YES;
                print-category YES;
        };
        channel "query" {
                file "/var/log/named/query.log" versions 4 size 4m;
                print-time YES;
                print-severity NO;
                print-category NO;
        };
        category default {
                "misc";
        };
        category queries {
                "query";
        };
};
```

- Les deux fichiers de logs utilisés dans notre cas seront :
  
  - `/var/log/named/misc.log` ;
  
  - `/var/log/named/query.log`.

- Leur utilités respectives sont : (🐱 a fourni les réponses, je les ai reformulées)
  
  - `misc.log` ⇒ Contiendra les informations générales sur le fonctionnement du serveur (erreurs, avertissements, etc.). C'est le fichier à consulter pour diagnostiquer les problèmes liés à la configuration ou au fonctionnement de BIND ;
  
  - `query.log` ⇒ Ce fichier-ci concernera par contre toutes les requêtes DNS reçues par le serveur BIND. Il sera très utilise pour analyser le trafic DNS, détecter des activités suspectes et ce genre de choses.

- > Les différences entre les deux fichiers a été décrite au point précédent.

- Les paramètres de configuration de chacun sont les suivants : (Explications par 🐱)
  
  - `misc.log` :
    
    - `versions 4` : Conserve 4 versions du fichier de log (rotation automatique).
    
    - `size 4m` : Limite la taille de chaque fichier à 4 Mo. Quand le fichier atteint cette taille, il est renommé et un nouveau fichier est créé.
    
    - `print-time YES` : Affiche l'horodatage (date et heure) pour chaque entrée de log.
    
    - `print-severity YES` : Affiche le niveau de gravité (ex. : INFO, ERROR, WARNING).
    
    - `print-category YES` : Affiche la catégorie du message (ex. : default, queries, config).
  
  - `query.log` :
    
    - `versions 4` et `size 4m` : Même logique de rotation que pour `misc.log`.
    
    - `print-time YES` : Affiche l'horodatage.
    
    - `print-severity NO` : Ne pas afficher le niveau de gravité.
    
    - `print-category NO` : Ne pas afficher la catégorie.

#### d. Validation de la configuration

**Démarrage du serveur**

Démarrer le serveur :

```shell
named
```

Ajouter `-g` pour un démarrage en avant-plan.

✅ Le serveur a bien démarré :

<img alt="image" src="https://github.com/user-attachments/assets/05169392-0f30-4860-b486-19143cf7ec21" />

**Test depuis un client**

✅ Bonne réponse depuis un client : (Il est possible que la première tentative échoue et qu'il faille réessayer)

<img alt="image" src="https://github.com/user-attachments/assets/17a6e4ba-fe5e-430a-8280-0a9c8e027645" />

> Giga flemme de faire tout le brol avec Wireshark, désolé…

### Ajout du résolveur dans les annonces DHCP

Voici le contenu du fichier `/etc/dhcp/dhcpd.conf` sur la machine *dhcp* après ajout du résolveur :

```
authoritative; #
default-lease-time 7200; #
max-lease-time 7200; #
subnet 192.168.0.0 netmask 255.255.255.0 {
        option domain-name-servers 192.168.0.2; # Nouvelle ligne
        option routers 192.168.0.254;
        option subnet-mask 255.255.255.0;
        range 192.168.0.10 192.168.0.100;
        option domain-name "woodytoys.lab";
}
```

## Sources et bibliographie

1. [Le Chat](https://chat.mistral.ai/)
