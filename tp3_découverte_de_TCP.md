# TP3 : Découverte de TCP

## 2. Découverte de l'en-tête TCP

<img width="2050" height="1286" alt="image" src="https://github.com/user-attachments/assets/7ef94609-d7d6-4dfc-abbb-8ca828655d52" />

| id.       | Champ                   | Exemple de valeur                                                         | #bits    | Utilité                                                                 |
| --------- | ----------------------- | ------------------------------------------------------------------------- | -------- | ----------------------------------------------------------------------- |
| <u>1</u>  | `tcp.srcport`           | `Source Port: 49132`                                                      | 16       | Spécifie le numéro de port de l'expéditeur                              |
| <u>2</u>  | `tcp.dstport`           | `Destination Port: 443`                                                   | 16       | Spécifie le numéro de port du destinataire                              |
| <u>3</u>  | `tcp.seq`               | `Sequence Number: 1 (relative sequence number)`                           | 32       | Quantifie les données envoyées                                          |
| <u>4</u>  | `tcp.ack`               | `Acknowledgment Number: 29 (relative ack number)`                         | 32       | Utilisé par le destinataire pour demander le segment TCP suivant        |
| <u>5</u>  | `tcp.hdr_len`           | `Header Length: 32 bytes (4)`                                             | 4        | Spécifie la longueur du header TCP (en 32 bits)                         |
| <u>6</u>  | `tcp.flags`             | `Flags: 0x010 (ACK)`                                                      | 8        | Indique les différents flags (URG, ACK, PSH, RST, SYN, FIN)             |
| <u>7</u>  | `tcp.window_size_value` | `Window: 476`                                                             | 16       | Taille de la fenêtre de réception                                       |
| <u>8</u>  | `tcp.checksum`          | `Checksum: 0x5a22 [unverified]`                                           | 16       | Somme de contrôle pour vérifier l'intégrité des données et de l'en-tête |
| <u>9</u>  | `tcp.urgent_pointer`    | `Urgent Pointer: 0`                                                       | 16       | Indique la fin des données urgentes si le flag URG est activé           |
| <u>10</u> | `tcp.options`           | `Options: (12 bytes), No-Operation (NOP), No-Operation (NOP), Timestamps` | variable | Contient des données optionnelles                                       |

ℹ️ Sources utilisées pour vérifier la véracité de ces données : [1] [2]

## 3. Questions sur l'en-tête TCP

1. Oui, la longueur de l'en-tête est variable selon la quantité de données présente dans le champ des options. On peut considérer que de base, soit quand ce dernier vaut 0, l'en-tête fait alors 20 octets (ou 160 bits). [2]

2. ?

3. [3] [4]

| Portée            | Catégorie                 | Description                                                                                                                                          |
| ----------------- | ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `[0 , 1023]`      | Well-Known Ports          | Ces ports sont utilisés par des systèmes pour des processus.                                                                                         |
| `[1024 , 49151]`  | Registered Ports          | Cette catégorie contient les ports qui ne peuvent pas être enregistrés auprès de l'IANA. Elle est utilisée par des services privés ou personnalisés. |
| `[49152 , 65535]` | Dynamic and Private Ports | Ce sont les ports enregistrés (ou peuvent l'être) auprès de l'IANA.                                                                                  |

4. Vulgairement dit, on a un gros ensemble de données à transmettre. TCP ne va pas tout envoyer d'un coup, on va segmenter ces données. Chacun de ces segments pourra être identifié par un numéro.
   Dans l'en-tête, ce numéro va identifier le numéro du premier octet de données dans l'ensemble du flux de données transmis, de sorte à pouvoir reconstituer ce dernier si nécessaire mais aussi détecter les pertes lors de la transmission. [5]
   
   
   Dans Wireshark, l'option d'affichage de numéros de séquence relatifs sert à ceci : Dans une transmission TCP classique, le numéro de séquence ne commence jamais à 0 pour des raisons de sécurité (car imprévisible). Or, Wireshark va offrir de considérer le premier numéro de la séquence comme 0 de sorte à améliorer la lisibilité des informations.

5. Ce champ va permettre au destinataire d'indiquer à l'expéditeur le numéro du segment prochainement attendu. Cela permet de vérifier qu'il n'y ait pas eu de pertes lors de la transmission d'un segment. [5]
   
   Ce champ est lié au champ Sequence Number car c'est le numéro de ce dernier qui sera incrémenté et inséré dans le champ Acknowledgement Number du segment prochainement renvoyé à l'expéditeur. Celui-ci sera marqué par un drapeau ACK pour indiquer qu'il contient un numéro d'accusé de réception valide. [5]

6. Le champ Window permet à chaque intervenant d'indiquer à l'autre la quantité de données qu'il est en mesure de recevoir et traiter correctement. Ça évite de surcharger l'un et donc de finalement compromettre la transmission.

## 4. Le payload TCP

## Sources

1. [NetworkLessons - TCP Header]([TCP Header](https://networklessons.com/ip-routing/tcp-header))

2. [Wikipedia - Transmission Control Protocol]([Transmission Control Protocol - Wikipedia](https://en.wikipedia.org/wiki/Transmission_Control_Protocol#TCP_segment_structure))

3. [aruba - TCP/UDP port number ranges](https://arubanetworking.hpe.com/techdocs/AOS-S/16.10/ATMG/WC/content/common%20files/tcp-por-num-ran.htm)

4. [StackExchange - What are the differences between the 3 port types?](https://superuser.com/a/956238)

5. [Syllabus Admin 1, 2.3 Le protocole TCP - V. Van den Schriek](https://vvandenschrieck.github.io/syllabus-admin-I/2-couche-transport/2.3.%20TCP.html)


