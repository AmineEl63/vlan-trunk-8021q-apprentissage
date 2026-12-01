# Ce que j'ai appris – Vidéo « VLAN, trunk, 802.1Q » (IT-Connect)

**Élève :** Boujahma Amine – classe E1B
**Date :** 1er décembre 2026
**Ressource étudiée :** [VLAN, trunk, 802.1Q : tout comprendre pour cloisonner son réseau](https://www.youtube.com/watch?v=F1j3ZKiw7UA) – chaîne IT-Connect (Florian), 30 min 46
**Version HackMD :** https://hackmd.io/@Aminnnnn63z/SyGiRH2yXx

---

## 1. Le sujet de la vidéo

La vidéo explique comment **cloisonner** (segmenter) le réseau d'une entreprise avec des **VLAN**. Elle part d'un réseau « à plat », montre ses problèmes, puis construit pas à pas la solution : VLAN, lien trunk, étiquette 802.1Q, routage entre les VLAN et filtrage avec des ACL. La théorie est d'abord animée, puis appliquée dans un lab **Cisco Packet Tracer**.

---

## 2. Le problème de départ : le réseau à plat

Dans un réseau à plat, tous les équipements (PC, serveurs, imprimantes) sont dans **un seul réseau**, par exemple 192.168.1.0/24, derrière une seule passerelle. J'ai retenu deux problèmes.

### Problème 1 : un seul domaine de broadcast (performances)

- Un **broadcast** est un message envoyé à tout le réseau local (par exemple une requête ARP ou DHCP). Le switch le recopie sur tous ses ports.
- Dans un réseau à plat, **chaque équipement reçoit et traite chaque broadcast**. C'est négligeable avec une dizaine de machines, mais pas avec plusieurs centaines.
- Sans protection contre les boucles (STP), **un câble mal branché** entre deux switchs crée un cercle. Les broadcasts tournent alors à l'infini, car une trame n'a pas de TTL, et s'accumulent jusqu'à paralyser le réseau : c'est la **tempête de broadcast**.

### Problème 2 : pas de segmentation (sécurité)

- Comme tout le monde entend les broadcasts, **n'importe quel appareil peut y répondre à la place du vrai destinataire** :
  - **usurpation ARP** : un attaquant répond « l'IP de la passerelle, c'est ma MAC ». Le PC lui envoie alors tout son trafic (attaque *man-in-the-middle*) ;
  - **empoisonnement LLMNR / NetBIOS** : quand un PC Windows cherche un nom qu'il ne trouve pas, il demande au réseau local. L'attaquant répond « c'est moi » et récupère l'identifiant et une empreinte du mot de passe de l'utilisateur.
- Un attaquant qui prend le contrôle d'**une seule machine** (par exemple via une pièce jointe piégée) atteint directement **toutes les autres** : c'est le **mouvement latéral**.
- Ces attaques ne marchent que **depuis l'intérieur du réseau local**, puisque les broadcasts ne traversent pas les routeurs. C'est pour ça qu'on ne peut pas compter uniquement sur la protection face à Internet.

---

## 3. La solution : les VLAN

### Qu'est-ce qu'un VLAN ?

Un **VLAN** (réseau local virtuel) découpe **un switch physique en plusieurs réseaux logiques séparés**. Chaque VLAN est son **propre domaine de broadcast** : un broadcast du VLAN 10 n'atteint jamais le VLAN 20. On regroupe les équipements par fonction (postes utilisateurs, serveurs, imprimantes…), et non par emplacement physique.

| Type de port | Rôle | Commande Cisco |
|---|---|---|
| **Access** | Un seul VLAN, pour brancher un équipement final (PC, imprimante) | `switchport mode access` puis `switchport access vlan 10` |
| **Trunk** | Plusieurs VLAN sur un seul câble, entre switchs ou vers un routeur | `switchport mode trunk` |

### Relier plusieurs switchs : le lien trunk

Sans trunk, il faudrait **un câble par VLAN** entre deux switchs. Le **trunk** transporte **tous les VLAN sur un seul câble**.

### L'étiquette 802.1Q et le VLAN natif

- Sur un trunk, chaque trame reçoit une petite **étiquette (tag) 802.1Q** qui indique son numéro de VLAN. Le switch qui la reçoit sait ainsi dans quel VLAN la remettre.
- Le **VLAN natif** est le seul VLAN dont les trames passent **sans étiquette** sur le trunk (VLAN 1 par défaut). Les deux côtés du trunk doivent avoir le même VLAN natif. Par sécurité, on le change souvent pour un VLAN inutilisé.

---

## 4. Faire communiquer les VLAN : le routage inter-VLAN

Deux VLAN sont deux réseaux différents : **il faut un routeur pour passer de l'un à l'autre**, exactement comme entre deux LAN.

La vidéo utilise la méthode **router-on-a-stick** (« routeur au bout d'un bâton ») :

- **un seul câble**, configuré en **trunk**, relie le switch au routeur ;
- sur le routeur, l'interface physique est découpée en **sous-interfaces**, une par VLAN (par exemple `g0/0.10` pour le VLAN 10) ;
- chaque sous-interface reçoit l'étiquette de son VLAN (`encapsulation dot1Q 10`) et l'adresse **passerelle** de ce VLAN.

```
interface g0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.254 255.255.255.0
```

C'est une différence avec mes TP de routage, où chaque réseau avait **son propre câble** vers le routeur : ici, un seul câble trunk suffit pour tous les VLAN.

---

## 5. Filtrer entre les VLAN : les ACL

Le routage inter-VLAN laisse de nouveau tout passer entre les VLAN. Pour que la segmentation protège vraiment, on **filtre le trafic** sur le routeur avec des **ACL étendues** : par exemple, autoriser les postes à joindre un serveur, mais interdire l'accès aux autres VLAN.

Ce que j'ai retenu sur les ACL :
- elles sont lues **de haut en bas**, et la **première règle** qui correspond s'applique ;
- un **deny implicite** bloque tout ce qui n'est pas autorisé à la fin ;
- une ACL **étendue** filtre la source, la destination et le protocole, et se place **près de la source**.

---

## 6. L'attaque rejouée sur le réseau segmenté

Une fois le réseau découpé en VLAN et filtré :
- un attaquant ne reçoit plus que les broadcasts **de son propre VLAN** ;
- il ne peut plus se faire passer pour un équipement d'un autre VLAN ;
- les ACL limitent ce qu'il peut atteindre ailleurs.

La segmentation **réduit la surface d'attaque** et **limite le mouvement latéral**, mais ne supprime pas tout risque à l'intérieur d'un même VLAN.

## 7. Les mesures complémentaires

La vidéo présente la segmentation comme **une couche de défense parmi d'autres**. Avec ce que j'ai vu dans mon TP 4, je fais le lien avec :

| Mesure | Ce qu'elle apporte |
|---|---|
| Port Security | Seuls les appareils autorisés peuvent se brancher sur une prise |
| DHCP Snooping | Bloque les faux serveurs DHCP |
| Dynamic ARP Inspection | Le switch vérifie chaque réponse ARP et jette les fausses (contre l'usurpation ARP) |
| Désactiver LLMNR et NetBIOS | Supprime la cible de l'empoisonnement sur les PC Windows |
| Changer le VLAN natif, couper les ports inutilisés | Réduit les possibilités d'attaque sur les switchs |

C'est le principe de **défense en profondeur** : plusieurs protections superposées plutôt qu'une seule.

---

## 8. La mise en pratique dans Packet Tracer

La seconde partie de la vidéo applique tout dans un lab Cisco Packet Tracer :
1. démonstration du broadcast sur le réseau à plat ;
2. création des VLAN et configuration des ports access ;
3. configuration du trunk entre SW1 et SW2 ;
4. configuration du routeur R1 en router-on-a-stick ;
5. trunk entre R1 et SW1, puis test du routage inter-VLAN ;
6. filtrage du trafic avec des ACL étendues.

---

## 9. Ce que je retiens

- Un réseau à plat est simple, mais il pose des problèmes de **performances** (broadcasts) et surtout de **sécurité** (usurpation, mouvement latéral).
- Un **VLAN** = un domaine de broadcast séparé. Un port **access** = un VLAN, un port **trunk** = plusieurs VLAN étiquetés en **802.1Q**.
- Pour faire communiquer des VLAN, il faut un **routeur** (router-on-a-stick avec des sous-interfaces), et des **ACL** pour décider de ce qui a le droit de passer.
- La segmentation est une **base de la cybersécurité réseau**, à compléter par les protections des switchs.

**Lien avec mes TP :** cette vidéo m'a aidé à comprendre pourquoi les VLAN et les trunks de mon TP 2, la sécurité des switchs de mon TP 4 et les ACL de mon TP 8 vont ensemble. La seule notion nouvelle pour moi est le **routage inter-VLAN en router-on-a-stick**.

---

## Source

- IT-Connect (Florian), [VLAN, trunk, 802.1Q : tout comprendre pour cloisonner son réseau](https://www.youtube.com/watch?v=F1j3ZKiw7UA), YouTube.
