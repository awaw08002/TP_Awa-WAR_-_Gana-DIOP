# TP DHCP avec Kea : partie client (Gana Diop)

**Auteur :** Gana Diop
**Binôme (serveur) :** Awa War
**Date :** 9 décembre 2026

Ce compte rendu couvre uniquement la partie **client** du TP. La partie serveur (installation et configuration de Kea, MySQL, API REST) a été réalisée par Awa War.

---

## 1. Objectif

Mettre en place un serveur DHCP Kea (côté Awa) et un client (côté Gana) situés sur deux machines distantes, puis :

- observer le cycle DHCP **DORA** (Discover, Offer, Request, ACK) avec Wireshark ;
- vérifier qu'une **réservation** par adresse MAC donne toujours la même IP ;
- vérifier qu'une MAC **non réservée** reçoit une adresse du pool ;
- vérifier que le bail est bien enregistré dans **MySQL** une fois Kea configuré avec cette base.

## 2. Environnement

| Élément | Valeur |
|---|---|
| Machine cliente | VM Ubuntu (UTM), utilisateur `ganadiop` |
| Client DHCP | ISC dhclient 4.4.3-P1 |
| Analyseur de paquets | Wireshark |
| Réseau de transport | Tailscale |
| IP Tailscale du client | 100.105.142.55 |
| IP Tailscale du serveur | 100.74.190.125 |
| Réseau du TP | 192.168.50.0/24 sur l'interface `vxlan0` |
| IP du serveur sur le tunnel | 192.168.50.1 |
| Pool distribué | 192.168.50.100 à 192.168.50.150 |
| MAC réservée du client | 02:00:00:aa:bb:01 |
| IP réservée | 192.168.50.10 |
| MAC de test (non réservée) | 02:00:00:aa:bb:02 |

## 3. Principe du tunnel VXLAN

Le DHCP fonctionne par **broadcast** sur un même réseau local, et Tailscale ne transporte pas ces broadcasts. On crée donc un réseau local virtuel (**VXLAN**) entre les deux machines. Il passe à l'intérieur de Tailscale. Kea écoute uniquement sur ce réseau, via l'interface `vxlan0`.

Création du tunnel côté client :

```bash
sudo ip link add vxlan0 type vxlan id 50 local 100.105.142.55 remote 100.74.190.125 dstport 4789 dev tailscale0
sudo ip link set vxlan0 address 02:00:00:aa:bb:01
sudo ip link set vxlan0 mtu 1200 up
```

Le client ne met **aucune adresse IP** sur `vxlan0` : c'est le DHCP qui la lui attribue. La MAC est fixée à `02:00:00:aa:bb:01` pour correspondre à la réservation configurée par Awa sur Kea.

## 4. Test du tunnel (ping)

Avec une adresse temporaire, on teste la liaison avec le serveur, puis on retire l'adresse :

```bash
sudo ip addr add 192.168.50.99/24 dev vxlan0
ping -c 3 192.168.50.1
sudo ip addr flush dev vxlan0
```

**Résultat :** 3 paquets envoyés, 3 reçus, 0 % de perte. Le tunnel fonctionne.

![Ping vers le serveur](captures/01-ping.png)

## 5. Installation du client DHCP et de Wireshark

```bash
sudo apt update
sudo apt install -y isc-dhcp-client wireshark
sudo usermod -aG wireshark $USER
```

L'ajout au groupe `wireshark` permet de capturer sans être root.

## 6. Étape 3 : observation du cycle DORA

Capture lancée sur `vxlan0` avec le filtre d'affichage `dhcp`, puis demande d'adresse :

```bash
sudo rm -f /tmp/tp.leases
sudo dhclient -v -lf /tmp/tp.leases vxlan0
ip -4 -br addr show vxlan0
```

Sortie de dhclient :

```
DHCPDISCOVER on vxlan0 to 255.255.255.255 port 67 interval 3
DHCPOFFER of 192.168.50.10 from 192.168.50.1
DHCPREQUEST for 192.168.50.10 on vxlan0 to 255.255.255.255 port 67
DHCPACK of 192.168.50.10 from 192.168.50.1
bound to 192.168.50.10 -- renewal in 278 seconds.
```

Résultat de `ip -4 -br addr show vxlan0` : `vxlan0 UNKNOWN 192.168.50.10/24`

### Les 4 paquets dans Wireshark

| Paquet | Envoyé par | Rôle |
|---|---|---|
| DISCOVER | Client (0.0.0.0 vers 255.255.255.255) | Le client cherche un serveur DHCP |
| OFFER | Serveur (192.168.50.1) | Le serveur propose 192.168.50.10 |
| REQUEST | Client (broadcast) | Le client demande l'adresse proposée |
| ACK | Serveur (192.168.50.1) | Le serveur confirme l'attribution |

Les 4 paquets portent le **même Transaction ID (xid) `0x1b61853`**, ce qui prouve qu'ils appartiennent au même échange. Les lignes 46 et 47 (REQUEST et ACK, environ 278 secondes plus tard) correspondent au renouvellement automatique du bail.

![Capture Wireshark DORA](captures/02-dora-wireshark.png)

![Adresse obtenue](captures/03-ip-obtenue.png)

## 7. Étape 4 : test de la réservation

### 7.1 Cinq demandes de suite

Avant chaque demande, le bail est libéré et l'adresse retirée de l'interface :

```bash
for i in 1 2 3 4 5; do
  sudo dhclient -r -lf /tmp/tp.leases vxlan0
  sudo ip addr flush dev vxlan0
  sudo rm -f /tmp/tp.leases
  sudo dhclient -lf /tmp/tp.leases vxlan0
  echo "Essai $i : $(ip -4 -br addr show vxlan0)"
done
```

**Résultat :** les 5 essais donnent `192.168.50.10/24`. La réservation est respectée à chaque fois.

![Cinq essais](captures/04-cinq-essais.png)

### 7.2 Contre-test avec une MAC non réservée

```bash
sudo dhclient -r -lf /tmp/tp.leases vxlan0
sudo ip addr flush dev vxlan0
sudo ip link set vxlan0 down
sudo ip link set vxlan0 address 02:00:00:aa:bb:02
sudo ip link set vxlan0 up
sudo rm -f /tmp/tp.leases
sudo dhclient -v -lf /tmp/tp.leases vxlan0
```

**Résultat :** avec la MAC `02:00:00:aa:bb:02`, Kea attribue **192.168.50.100**, première adresse du pool. La réservation ne s'applique donc qu'à la MAC `02:00:00:aa:bb:01`.

![MAC non réservée](captures/05-mac-non-reservee.png)

### 7.3 Retour à la MAC réservée

Même procédure en remettant la MAC `02:00:00:aa:bb:01`.

**Résultat :** `192.168.50.10` revient. La réservation suit la MAC, pas la machine.

![Retour à la MAC réservée](captures/06-retour-reservation.png)

### 7.4 Après redémarrage de Kea

Après un redémarrage du service Kea côté serveur (`sudo systemctl restart kea-dhcp4-server`), une nouvelle demande a été faite.

**Résultat :** DORA complet, `192.168.50.10` attribué. La réservation survit au redémarrage, car elle est dans la configuration de Kea et non dans l'état du service.

![Après redémarrage de Kea](captures/04b-apres-redemarrage-kea.png)

## 8. Étape 5 : bail enregistré dans MySQL

Awa a configuré Kea avec une base MySQL (`lease-database` de type `mysql`) et le hook `lease_cmds` pour l'API REST. Une fois Kea redémarré avec cette configuration, le client a refait une demande pour créer un bail dans la nouvelle base :

```bash
sudo dhclient -r -lf /tmp/tp.leases vxlan0
sudo ip addr flush dev vxlan0
sudo rm -f /tmp/tp.leases
sudo dhclient -v -lf /tmp/tp.leases vxlan0
ip -4 -br addr show vxlan0
ip link show vxlan0
```

**Résultat :** DORA complet, adresse `192.168.50.10/24`, MAC `02:00:00:aa:bb:01`. Ces deux valeurs ont été transmises à Awa, qui a vérifié le bail côté serveur avec l'API REST (`lease4-get-all`) et une requête MySQL sur la table `lease4`.

![Bail après passage à MySQL](captures/07-bail-mysql.png)

Les captures de l'API REST et de la requête MySQL sont réalisées côté serveur par Awa War et figurent dans son fichier `partie-serveur.md`.

## 9. Difficultés rencontrées

| Problème | Cause | Solution |
|---|---|---|
| `can't create /tmp/tp.leases: Permission denied` | Le fichier de bail existait déjà avec de mauvais droits (créé par un autre utilisateur) | Sans conséquence : l'adresse est attribuée quand même. Suppression du fichier avec `sudo rm -f` entre les essais |
| `Error: ipv4: Address already assigned` pendant les 5 essais | `dhclient -r` arrête le client mais ne retire pas toujours l'adresse de l'interface | Ajout de `sudo ip addr flush dev vxlan0` avant chaque demande |
| Capture Wireshark refusée ou interface absente | Groupe `wireshark` non actif dans le terminal | `newgrp wireshark` ou ajout au groupe puis reconnexion |
| Colonne Info coupée dans Wireshark | Fenêtre trop étroite | Agrandissement de la fenêtre |
| Mot de passe `sudo` refusé une fois | Erreur de saisie | Nouvelle saisie |

## 10. Nettoyage de fin de TP

```bash
sudo dhclient -r -lf /tmp/tp.leases vxlan0
sudo ip link del vxlan0   # optionnel : supprime le tunnel
```

## 11. Conclusion

Ce TP a permis de voir concrètement le fonctionnement du DHCP et de Kea :

- le cycle **DORA** est visible dans Wireshark, avec un `xid` identique sur les 4 paquets ;
- une **réservation** par MAC donne toujours la même adresse (`192.168.50.10`), même après libération du bail ou redémarrage de Kea ;
- une MAC **non réservée** reçoit une adresse du pool (`192.168.50.100`) ;
- le bail est enregistré dans **MySQL** et consultable par l'API REST.

Le tunnel VXLAN à l'intérieur de Tailscale a été nécessaire car le DHCP repose sur le broadcast, que Tailscale ne transporte pas. Le travail en binôme à distance a demandé une bonne coordination avec Awa à chaque étape.
