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
   
   



## Sources et bibliographie

1. https://chat.mistral.ai/chat/4f67d787-2865-4b7f-a987-397b9a0bc3b5 (risque d'expiration fin 2025)

2. https://www.geeksforgeeks.org/computer-networks/network-time-protocol-ntp/
