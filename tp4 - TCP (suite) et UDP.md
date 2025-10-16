# TP4 - TCP (suite) et UDP

## 2. Échauffement

1. Une seule conversation.
   
   ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-15-16-35-22-image.png)

2. - Cette connexion semble concerner la transmission d'une image.
     
     ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-15-16-42-02-image.png)
   
   - Les numéros des trames commençant cette connexion sont le 1, 2 et 3, du fait de la présence de SYN dans la 1, SYN ACK dans la 2 et enfin ACK dans la 3.
     
     ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-15-16-40-22-image.png)

3. - _Question pas tout-à-fait claire ?_
   
   - _Pareil._
   
   - Les segments pourvus d'un drapeau ACK sont envoyés quasiment systématiquement pour confirmer bonne réception du segment précédent.

4. - Sens client vers serveur.
     
     ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-15-16-51-29-image.png)
   
   - Sens serveur vers client.
     
     ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-15-16-52-22-image.png)

5. La trames impliquées dans la terminaison de la connexion sont les trames 38, 39 et 40, du fait de la présence du drapeau FIN dès la 38.
   
   ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-15-16-54-46-image.png)

## 3. Retransmissions

1. - Wireshark envisage qu'une trame est une retransmission s'il y a présence du drapeau PSH.
   
   - RTO ⇒ Retransmission timeout. C'est un timer lié à la transmission d'un segment par l'expéditeur. Si ce dernier ne reçoit pas de retour de la part du destinataire avant que le timer se soit écoulé, un renvoi du segment sera effectué.
   
   - Il augmente.
     
     ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-15-17-08-59-image.png)
   
   - Cette capture semble indiquer un éventuel de connexion entre les deux intervenants de la transmission. On constate ici que le même segment est renvoyé plusieurs fois et aucun retour n'est founi par le destinataire de celui-ci.

2. - Il y en a trois.
   
   - Car un segment a été perdu
   
   - Oui, l'expéditeur finit par renvoyer le segment perdu.
   
   - Ce mécanisme s'appelle TCP DUP ACK. [1]
   
   - TCP DUP ACK est un autre mécanisme permettant de détecter et résoudre la perte de données. Précédemment, les segments perdus étaient retransmis une fois qu'un timer maintenu par l'expéditeur a expiré avant la réception d'un ACK par le destinataire. Maintenant, le destinataire informe directement l'expéditeur qu'il a reçu un segment « supérieur » à celui attendu. Il fait cela trois fois avant que l'expéditeur renvoie d'urgence le segment perdu pour solutionner le problème. [1]

3. *Non fait*

## 4. Les options TCP

💡 *« Pour chaque option listée ci-dessous, … » Ci-dessous = Où ça ?*

- Voici un segment portant ces options TCP :
  
  ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-16-11-16-44-image.png)

- La longueur « de base » d'un en-tête TCP est 20 octets (donc quand le champ options est vide et vaut donc 0 octet). Puisqu'ici le champ des options a un poids de 12 octets, cela signifie qu'au total l'en-tête a un poids de 32 octets.

- Il y a plusieurs occasions et types de segments où le champ des options est utilisé. Par exemple pour une ouverture de connexion par un client, soit un segment pourvu du drapeau SYN, les options sont utilisées ne fusse que pour indiquer au serveur destinataire la taille maximale de segments que peut traiter le client. [2]

- Le site GeeksforGeeks a un article qui fournit de très bons exemple de valeurs pour ces options : [2]
  
  - `Kind`
  
  - `Length`
  
  - … (voir source n°2 pour davantage d'exemples)

- Voici ci-dessous une table décrivant les différentes options citées dans le syllabus de TP : [3]

| Option         | Description                                                                                                                                                                                                                                                                                                                   |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `MSS`          | « Il s'agit de la plus grande quantité de données, exprimée en octets, que TCP est prêt à recevoir dans un seul segment. » [4]                                                                                                                                                                                                |
| `SACK`         | Permet à l'expéditeur de prendre connaissance des « trous » éventuels dans la mémoire tampon du destinataire et de les combler. [5][6]                                                                                                                                                                                        |
| `Timestamp`    | Il permet de mesurer la performance du lien entre deux pairs. Si ces derniers ont une estimation du temps moyen requis pour transmettre des données entre eux (engendré par les différents supports de transmission les séparant), ça leur permet d'ajuster leurs minuteurs TCP de sorte à minimiser les fausses alertes. [7] |
| `Window Scale` | C'est l'option qui permet à l'un d'informer l'autre de sa « capacité de traitement », soit c'est ce paramètre qui va limiter la taille de segments TCP transmis pour éviter de surcharger la mémoire tampon d'un des pairs. [8][9]                                                                                            |
| `No Operation` | Ce n'est pas vraiment une option. C'est simplement utilisé comme séparateur d'options. [10]                                                                                                                                                                                                                                   |

## Sources et bibliographie

1. [What Does TCP DUP ACK Mean? | Baeldung on Computer Science](https://www.baeldung.com/cs/tcp-duplicate-acknowledgment-packet)
2. [Options Field in TCP Header - GeeksforGeeks](https://www.geeksforgeeks.org/computer-networks/options-field-in-tcp-header/)
3. [Transmission Control Protocol - Wikipedia](https://en.wikipedia.org/wiki/Transmission_Control_Protocol#TCP_segment_structure)
4. [Transmission Control Protocol - Wikipedia](https://en.wikipedia.org/wiki/Transmission_Control_Protocol#Maximum_segment_size)
5. [Transmission Control Protocol - Wikipedia](https://en.wikipedia.org/wiki/Transmission_Control_Protocol#Selective_acknowledgments)
6. [Selective Acknowledgments (SACK) in TCP - GeeksforGeeks](https://www.geeksforgeeks.org/computer-networks/selective-acknowledgments-sack-in-tcp/)
7. [How TCP Works - The Timestamp Option](https://www.networkdatapedia.com/post/2018/10/08/how-tcp-works-the-timestamp-option)
8. [TCP window scale option - Wikipedia](https://en.wikipedia.org/wiki/TCP_window_scale_option)
9. [What is TCP Window Scaling? - GeeksforGeeks](https://www.geeksforgeeks.org/computer-networks/what-is-tcp-window-scaling/)
10. [TCP Header Anaylsis - Section 6: TCP Options](https://www.firewall.cx/networking/network-protocols/tcp-udp-protocol/tcp-options.html)
