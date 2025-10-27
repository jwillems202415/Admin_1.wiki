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

## 5. L'outil Dig

1. La réponse suivante a été rédigée avec l'aide de l'outil *Le Chat*, de Mistral AI [6] :
   
   ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-26-19-01-04-image.png)
   
   **1. Informations de l'entête**
   
   ```
   ; <<>> DiG 9.18.39-0ubuntu0.24.04.2-Ubuntu <<>> www.ephec.be
   ```
   
   → Cette ligne nous montre la version de `dig` ainsi que la commande effectuée.
   
   **2. Options globales**
   
   ```plaintext
   ;; global options: +cmd
   ```
   
   → Indique les options globales utilisées pour la requête
   
   **3. En-tête de la réponse**
   
   ```plaintext
   ;; Got answer:
   ;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 39115
   ```
   
   - **`Got answer`**: La requête a bien reçu une réponse.
   
   - **`opcode: QUERY`**: L'opération était une requête DNS standard.
   
   - **`status: NOERROR`**: La requête a été effectuée avec succès.
   
   - **`id: 39115`**: L'identifiant unique de cette requête.
   
   **4. Drapeaux**
   
   ```plaintext
   ;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
   ```
   
   - **`qr`**: Query Response (ceci est une réponse et non pas une requête).
   - **`rd`**: Recursion Desired (Le client demande au serveur de résoudre la requête en utilisant la récursion).
   - **`ra`**: Recursion Available (Le serveur prendre en charge les requêtes récursives).
   - **`QUERY: 1`**: 1 question a été demandée.
   - **`ANSWER: 1`**: 1 réponse a été reçue.
   - **`AUTHORITY: 0`**: Aucune entrée autoritaire n'a été retournée.
   - **`ADDITIONAL: 1`**: 1 entrée additionnelle (e.g., EDNS) a été ajoutée.
   
   **5. Pseudo-section EDNS**
   
   ```plaintext
   ;; OPT PSEUDOSECTION:
   ; EDNS: version: 0, flags:; udp: 65494
   ```
   
   - **EDNS**: Mécanismes d'extension pour DNS, utilisés pour augmenter la taille des paquets UDP afin d'obtenir des réponses plus volumineuses.
   - **`udp: 65494`**: Taille maximale de la charge utile UDP prise en charge par le serveur.
   
   **6. Section de question**
   
   ```plaintext
   ;; QUESTION SECTION:
   ;www.ephec.be.                  IN      A
   ```
   
   - **`www.ephec.be.`**: Le nom d'hôte faisant l'objet de la requête.
   - **`IN`**: Classe internet (standard pour les requêtes DNS).
   - **`A`**: Le type de requête (enregistrement A, qui associe un nom d'hôte à une adresse IPv4).
   
   **7. Section de la réponse**
   
   ```plaintext
   ;; ANSWER SECTION:
   www.ephec.be.           2592    IN      A       185.162.31.218
   ```
   
   - **`www.ephec.be.`**: Le nom d'hote.
   - **`2592`**: Le TTL (Time To Live) en secondes. Cette entrée expirera au bout de 2592 secondes (43,2 minutes).
   - **`IN`**: Classe internet.
   - **`A`**: Le type d'entrée (Ici adresse IPv4).
   - **`185.162.31.218`**: L'adresse IPv4 de `www.ephec.be`.
   
   **8. Métadonnées de la requête**
   
   ```plaintext
   ;; Query time: 11 msec
   ;; SERVER: 127.0.0.53#53(127.0.0.53) (UDP)
   ;; WHEN: Sun Oct 26 18:41:00 CET 2025
   ;; MSG SIZE  rcvd: 57
   ```
   
   - **`Query time: 11 msec`**: Le temps qui fut requis pour recevoir la réponse.
   - **`SERVER: 127.0.0.53#53`**: Le serveur DNS ayant répondu à la requête (Ici, c'est le serveur DNS local sur le pot 53).
   - **`WHEN: Sun Oct 26 18:41:00 CET 2025`**: Horodatage de la requête.
   - **`MSG SIZE rcvd: 57`**: La taille en octets de la réponse.![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-26-19-02-40-image.png)

2. Pour citer la documentation du manuel Linux « *Bien que dig soit normalement utilisé avec des arguments en ligne de commande, il dispose également d'un mode batch permettant de lire les requêtes de recherche à partir d'un fichier. Un bref résumé de ses arguments et options en ligne de commande s'affiche lorsque l'option -h est spécifiée. Contrairement aux versions précédentes, l'implémentation BIND 9 de dig permet d'émettre plusieurs requêtes à partir de la ligne de commande.*
   
   *À moins qu'il ne soit demandé d'interroger un serveur de noms spécifique, dig essaiera chacun des serveurs répertoriés dans /etc/resolv.conf.*
   
   *Lorsque aucun argument ou option de ligne de commande n'est spécifié, dig effectuera une requête NS pour « . » (la racine).* » (Traduit avec DeepL.com (version gratuite)) [7]
   
   Cela signifie concrètement que l'utilisataire `dig` effecture une requête aux serveurs à la racine de toute la hiérarchie du DNS.

3. Cette résolution a été réalisée avec l'aide de l'outil Le Chat [6].
   
   1. Trouver les serveurs DNS faisant autorité pour le domaine `.be` :
      
      ```shell
      dig @a.root-servers.net be NS
      ```
      
      ⇒ Les serveurs racine renvoient les serveurs DNS faisant autorité pour `.be` :
      
      ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-27-10-46-11-image.png)
   
   2. Interroger les serveurs DNS de `.be` pour `ephec.be` :
      
      ```shell
      dig @a.nsset.be ephec.be NS
      ```
      
      ⇒ Les serveurs DNS de `.be` renvoient les serveurs faisant autorité pour `ephec.be` :
      
      ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-27-10-50-26-image.png)
   
   3. Interroger les serveurs DNS de `ephec.be` pour `www.ephec.be` :
      
      ```shell
      dig @ns1.belnet.be www.ephec.be A
      ```
      
      ⇒ Les serveurs DNS de `ephec.be` renvoient l’adresse IP de `www.ephec.be` :
      
      ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-27-10-52-41-image.png)

4. Les commandes à effectuer ont été suggérées par l'outil Le Chat [6].
   
   - En utilisant UDP :
     
     ```shell
     time dig @a.root-servers.net . NS
     ```
     
     ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-27-10-57-10-image.png)
     
     **⇒ Temps écoulé : `0,055 s`.**
   
   - En utilisant TCP :
     
     ```shell
     time dig +tcp @a.root-servers.net . NS
     ```
     
     ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-27-10-57-47-image.png)
     
     **⇒ Temps écoulé : `0.072 s`**

## Sources et bibliographie

1. https://chat.mistral.ai/chat/4f67d787-2865-4b7f-a987-397b9a0bc3b5 (risque d'expiration fin 2025)

2. https://www.geeksforgeeks.org/computer-networks/network-time-protocol-ntp/

3. https://www.geeksforgeeks.org/computer-networks/dns-message-format/

4. https://www.geeksforgeeks.org/computer-networks/why-does-dns-use-udp-and-not-tcp/

5. https://www.malekal.com/changer-configuration-serveurs-dns-linux/#Modifier_les_DNS_dans_etcresolvconf

6. https://chat.mistral.ai/

7. https://linuxhandbook.com/etc-hosts-file/

8. https://linux.die.net/man/1/dig
