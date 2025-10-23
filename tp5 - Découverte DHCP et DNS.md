# TP5 - Découverte DHCP et DNS

## 2. DHCP : Analyse d’un échange DORA

1. Il s'agit d'UDP. Les ports utilisés sont les numéros 67 et 68.
   
   ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-16-15-42-09-image.png)

2. 

| n° trame | IP source     | IP destination    | MAC source          | MAC destination     | justification unicast/broadcast                                                                                                                                                                        |
| -------- | ------------- | ----------------- | ------------------- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1        | `0.0.0.0`     | `255.255.255.255` | `00:0b:82:01:fc:42` | `ff:ff:ff:ff:ff:ff` | Le client utilise du broadcast car il n'a aucune idée à qui il doit s'adresser, donc c'est comme s'il criait sur le réseau pour chercher à qui s'adresser, en espérant une réponse.                    |
| 2        | `192.168.0.1` | `192.168.0.10`    | `00:08:74:ad:f1:9b` | `00:0b:82:01:fc:42` | Le routeur (supposé) répond au client et lui proposant une adresse IP.                                                                                                                                 |
| 3        | `0.0.0.0`     | `255.255.255.255` | `00:0b:82:01:fc:42` | `ff:ff:ff:ff:ff:ff` | Le client accepte l'offre du routeur, toujours en le « criant » sur le réseau pour indiquer qu'il a accepté l'adresse IP proposée, et qu'il ne faut donc plus tenter de la recevoir auprès du routeur. |
| 4        | `192.168.0.1` | `192.168.0.10`    | `00:08:74:ad:f1:9b` | `00:0b:82:01:fc:42` | Le routeur confirme au client que l'adresse IP lui a bien été assignée.                                                                                                                                |

3. Non. Dans les options de DHCP, on voit que le client réquisitionne l'adresse IP `0.0.0.0`, impliquant donc qu'il ne demande pas une adresse IP particulière. (information confirmée par Le Chat [1])
   
   ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-23-11-28-42-image.png)

4. L'adresse IP `192.168.0.10` est assignée au client (1) pour un temps de 60 minutes (2).
   
   ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-23-11-31-20-image.png)

5. Oui. En consultant la liste des paramètres de requête, on observe qu'il demande aussi :
   
   - Le masque de sous-réseau ;
   
   - L'adresse IP du routeur (puisque la machine qui répond au client n'est pas forcément un routeur, il peut s'agir d'un serveur DHCP « indépendant ».) ;
   
   - L'adresse IP du serveur DNS ;
   
   - L'adresse IP d'un serveur NTP [2].
   
   ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-23-11-35-41-image.png)

6. Plusieurs autres informations sont transmises au client en plus de l'adresse IP offerte. On peut, parmi ces informations, relever ces dernières : [1]
   
   - IP Address Lease Time ⇒ La durée totale qu'un client peut utiliser un adresse IP qui lui a été assignée ;
   
   - Renewal Time (T1) ⇒ Quand est-ce que le client est invité à revenir vers le serveur DHCP qui lui avait assigné son adresse IP pour renouveler le bail avant son expiration ;
   
   - Rebinding Time (T2) ⇒ Si le serveur original ne répond plus, à partir de combien de temps est-ce que le client doit renégocier une adresse IP avec un autre serveur DHCP.

## 3. DNS : Premières observations

Note : Le trafic DNS analysé ici a été réalisé avec un ping vers example.com. Effectivement, de plus en plus de navigateurs (dont le mien) encouragent l'utilisation du DNS over HTTPS, qui encapscule des requêtes DNS dans du HTTPS, augmentant considérablement la sécurité et protection de notre trafic DNS.

1. L'en-tête DNS contient plusieurs champs : [3]
   
   ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-23-12-26-38-image.png)
   
   1. Identification ⇒ Constitué de 16 bits utilisés pour assurer que la réponse qui sera fourni est accordée avec la requête envoyée par le client (soit c'est ce qui permet de lier une réponse à une requête) ;
   
   2. Flags ⇒ 16 bits aussi, ce champ contient plusieurs sous-champs. Il permet d'activer ou non des drapeaux ;
   
   3. Number of Questions ⇒ Encore 16 bits de long, ce champ est lui utilisé pour spécifier le nomnre de questions présentes dans la section « Question Section » du message.
   
   4. A number of answer RRs ⇒ Toujours 16 bits, ça spécifie cette fois le nombre de réponses (answer records) du message.
   
   5. A number of authority RRs ⇒ Une nouvelle fois 16 bits, ça donne cette fois le nombre d'entrées dans la section « Authoritative » du message (J'avoue aussi que je ne suis pas certain de ce que c'est) ;
   
   6. A number of additionnal RRs ⇒ Je vous laisse deviner la longueur de ce champ-ci (indice : 16 bits). Cette fois, il tiendrait des entrées additionnelles pour aider les résolveurs (une nouvelle fois, je ne suis pas sûr de comprendre à quoi ça sert).

2. DNS utilise principalement UDP mais il arrive aussi que TCP soit employé. UDP est préféré car il s'agit d'un protocole dit « sans connexion », donc il n'y pas besoin d'établir une connexion bout-en-bout entre deux machines, mais aussi car UDP est plus rapide et plus léger que TCP, ce qui a tendance à alléger la charge sur les serveurs DNS. [4]

3. Le port 53 est le port utilisé pour le DNS. [4]

4. Dans mon cas, la requête DNS a été envoyée à mon routeur car c'est lui le serveur DNS principal de mon foyer. La plupart des routeurs domestiques font aujourd'hui office de routeur, serveur DNS mais aussi serveur DHCP en même temps. Je pourrais toutefois modifier la configuration de mon ordinateur pour qu'il transmette ses requêtes DNS à un autre serveur, comme `1.1.1.1` ou encore `8.8.8.8`.

## 4. Résolveur DNS

1. Notre machine sait quelle serveur DNS contacter car, dans la majorité des cas, elle a demandé cette information à un serveur DHCP. Cette dernière peut effectivement être modifiée sur Linux. On peut soit le faire « comme tout le monde » et aller dans les divers menus de l'interface graphique, ou alors on ouvre le fichier `resolv.conf`, puis on y ajoute par exemple une entrée `nameserver 1.2.3.4`. [5]

2. Comme dit plus tôt, cette information fut transmise à notre machine par un serveur DHCP lorsque celle-ci a émis une demande pour recevoir une adresse IP.

3. - `/etc/hosts` ⇒ Autrefois ce fichier était très utilisé dans le but de traduire des adresses IP en des noms de domaine. Cependant, cette fonctionnalité est aujourd'hui assurée par le DNS. On peut encore se servir de ce fichier aujourd'hui pour faire des traductions plus « manuelles ». [1][6]
   
   - `/etc/host.conf` ⇒ Ce fichier sert à configurer comment le système résout les noms de domaine (quel ordre, via qui, avec quelle priorité…) [1]
   
   - `/etc/resolv.conf` ⇒ Ce fichier contient des paramètres qui concernent le résolveur de nom du système. [1]
   
   Le Chat nous donne le tableau de comparaison suivant : [1]
   
   | File               | Role                                                                                 | Example Use Case                                |
   | ------------------ | ------------------------------------------------------------------------------------ | ----------------------------------------------- |
   | `/etc/hosts`       | Maps hostnames to IPs (static entries).                                              | Blocking a site or testing locally.             |
   | `/etc/host.conf`   | Configures **order** of hostname resolution (e.g., `/etc/hosts` first or DNS first). | Rarely used (replaced by `/etc/nsswitch.conf`). |
   | `/etc/resolv.conf` | Configures **DNS servers** and search domains for resolution.                        | Setting Google DNS (`8.8.8.8`).                 |

4. Pour éditer le serveur DNS utilisé par le système, il faut d'abord ouvrir le fichier `/etc/resolv.conf` :
   
   ```shell
   sudo nano /etc/resolv.con
   ```
   
   Une fois que cela est fait, il faut rajouter l'entrée suivante :
   
   ```
   nameserver 1.1.1.1
   ```
   
   Puis sauver.
   
   **Démonstration**
   
   Avant le changement, en faisant un ping vers example.com :
   
   
   
   dddd
   
   ## Sources et bibliographie

https://chat.mistral.ai/chat/4f67d787-2865-4b7f-a987-397b9a0bc3b5 (risque d'expiration fin 2025)

https://www.geeksforgeeks.org/computer-networks/network-time-protocol-ntp/

https://www.geeksforgeeks.org/computer-networks/dns-message-format/

https://www.geeksforgeeks.org/computer-networks/why-does-dns-use-udp-and-not-tcp/

https://www.malekal.com/changer-configuration-serveurs-dns-linux/#Modifier_les_DNS_dans_etcresolvconf

https://linuxhandbook.com/etc-hosts-file/
