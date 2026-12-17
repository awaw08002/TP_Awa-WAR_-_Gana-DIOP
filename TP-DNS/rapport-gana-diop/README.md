# Rapport de Gana Diop — TP DNS (BIND9) et DHCP (Kea), groupe 10

**Auteur de ce rapport :** Gana Diop
**Binôme :** Awa War (DNS primaire ns1) — son rapport est dans son propre dossier du dépôt.
**Domaine :** `groupe10.lab` — **Réseau du TP :** `192.168.10.0/24`

Ce dossier documente ce que j'ai réalisé : le serveur DHCP (Kea), le DNS secondaire (ns2), le serveur web (srv-web) et le poste client (client1), avec mes captures de validation.

## 1. Architecture

| Machine | Rôle | Adresse du TP | Responsable |
|---|---|---|---|
| ns1 | DNS primaire, cache récursif | 192.168.10.10 | Awa |
| ns2 | DNS secondaire, cache récursif | 192.168.10.11 | Gana |
| dhcp | Serveur DHCP Kea | 192.168.10.5 | Gana |
| srv-web | Serveur web, SSH, noVNC | 192.168.10.20 | Gana |
| client1 | Client DHCP et poste de test | 192.168.10.100 (bail) | Gana |

**Environnement.** Machines virtuelles Ubuntu 26.04 LTS (ARM64) sous UTM, sur un Mac.

**Réseau commun.** Awa et moi ne sommes pas au même endroit, donc pas sur le même Wi-Fi. Les machines sont reliées par **ZeroTier**, qui crée un réseau virtuel de niveau 2 (un câble Ethernet virtuel). Les adresses 192.168.10.x sont portées par l'interface ZeroTier de chaque machine, et le réseau ZeroTier lui-même est en `10.72.131.0/24` (par exemple srv-web en `10.72.131.246`). Comme ZeroTier relaie aussi les messages de diffusion, le DHCP fonctionne à travers ce réseau.

## 2. Préparation des machines

Avant ZeroTier, les machines ont été préparées sur le Wi-Fi local (adresses `192.168.1.x`).

**srv-web.** SSH actif (port 22), serveur VNC en local sur le port 5902, noVNC (websockify) sur le port 6080.

![srv-web : adresse](captures/01_srvweb_ip.jpg)
![srv-web : SSH sur le port 22](captures/02_srvweb_ssh_port22.jpg)
![srv-web : SSH depuis le Mac](captures/03_srvweb_ssh_depuis_mac.jpg)
![srv-web : noVNC dans le navigateur](captures/04_srvweb_novnc_navigateur.jpg)
![srv-web : ports VNC 5902 et noVNC 6080](captures/05_srvweb_ports_vnc.jpg)

**dhcp et ns2.** Chaque clone reçoit une adresse MAC aléatoire pour éviter les conflits d'adresses.

![dhcp : adresse](captures/06_dhcp_ip.jpg)
![ns2 : adresse](captures/08_ns2_ip.jpg)
![ns2 : BIND9 installé](captures/09_ns2_install_bind9.jpg)

## 3. Réseau commun (ZeroTier)

Pings entre les machines sur les adresses du TP, tous à 0 % de perte. Les environ 200 ms vers ns1 s'expliquent par la distance entre les deux sites.

![dhcp vers ns1](captures/11_ping_dhcp_vers_ns1.jpg)
![ping ns1](captures/12_ping_ns1.jpg)
![ping srv-web](captures/13_ping_srvweb.jpg)
![ping ns2 et srv-web](captures/14_ping_ns2_srvweb.jpg)
![ping dhcp](captures/15_ping_dhcp.jpg)
![client1 vers dhcp](captures/18_client1_ping_dhcp.jpg)

## 4. DHCP (Kea)

Kea écoute sur l'interface ZeroTier de la machine dhcp et distribue, pour `192.168.10.0/24` : une adresse dans un pool, les serveurs DNS `192.168.10.10` et `192.168.10.11`, le nom de domaine et le domaine de recherche `groupe10.lab`.

![Test de syntaxe de Kea](captures/07_dhcp_kea_test_syntaxe.jpg)
![Configuration de Kea](captures/19_dhcp_kea_config.jpg)
![Kea actif](captures/16_dhcp_kea_actif.jpg)

**Côté client.** `dhclient -v` sur client1 montre les quatre étapes DHCP (DISCOVER, OFFER, REQUEST, ACK) : l'adresse `192.168.10.100` est attribuée par `192.168.10.5`.

![Échange DHCP de client1](captures/20_client1_dhcp_dora.jpg)
![Adresses de client1](captures/17_client1_adresses.jpg)
![Bail de client1](captures/21_client1_ip_bail.jpg)

## 5. DNS (BIND9)

### Zones

La zone directe `groupe10.lab` contient les enregistrements SOA, NS (ns1, ns2), MX, TXT, A (ns1, ns2, dhcp, srv-web), les alias CNAME `ssh` et `novnc` vers srv-web, et un enregistrement `test` (192.168.10.99) utilisé pour tester la propagation. La zone inverse est répliquée sur ns2.

![PTR interrogé sur ns2](captures/22_ptr_via_ns2.jpg)
![nslookup sur ns2](captures/24_nslookup_ns2.jpg)

### Cache récursif (ns2)

Deux requêtes identiques : 859 ms la première fois, 1 ms la seconde, car la réponse vient du cache. Le numéro de version de BIND est masqué (`version "none"`).

![Cache de ns2](captures/10_ns2_cache_dig.jpg)

### Secondaire et propagation

ns2 est configuré en `secondary`. Après `rndc retransfer`, la zone et l'enregistrement `test` sont à jour sur ns2.

![Retransfert, serial 2026121602](captures/25_retransfert_serial_02_test.jpg)
![Serial 2026121603 sur ns2](captures/26_serial_ns2_03.jpg)
![Enregistrement test sur ns2](captures/27_test_record_ns2.jpg)
![Statut de la zone secondaire](captures/34_retransfert_zone_secondaire.jpg)

## 6. Accès à srv-web par le nom

| Test | Résultat |
|---|---|
| `ping -c 2 srv-web` (nom court) | Réussi, 0 % de perte |
| `ssh ganadiop@ssh.groupe10.lab` (alias CNAME) | Réussi |
| `ssh ganadiop@192.168.10.20` | Réussi |
| `curl http://192.168.10.20` | Page par défaut d'Apache |
| noVNC depuis client1 (`http://10.72.131.246:6080`) | Réussi |

Le ping en nom court prouve que le domaine de recherche distribué par Kea est appliqué sur client1.

![Résolution et ping en nom court](captures/28_tests_finaux_client1.jpg)
![Résolution par ns1 et ns2](captures/37_dns_ns1_ns2_depuis_client1.jpg)
![Ping en nom court et SSH par nom](captures/38_ping_nom_court_et_ssh_par_nom.jpg)
![SSH actif sur srv-web](captures/29_srvweb_ssh_actif.jpg)
![SSH par adresse IP](captures/30_ssh_par_ip.jpg)
![Page Apache](captures/23_web_apache_curl.jpg)
![noVNC : page de connexion](captures/31_novnc_page_connexion.jpg)
![noVNC : bureau de srv-web](captures/32_novnc_acces_client1.jpg)

## 7. Sécurisation

**Transfert de zone refusé sans clé.** `dig @192.168.10.10 groupe10.lab AXFR` échoue avec « Transfer failed ».

![AXFR sans clé](captures/35_axfr_sans_cle.jpg)

**Transfert de zone accepté avec la clé TSIG.** 13 enregistrements sont transférés en TCP, la réponse est signée par `transfer-key` (hmac-sha256) avec le statut NOERROR. Le contenu de la clé n'est jamais affiché.

![AXFR avec clé TSIG](captures/33_axfr_avec_cle_tsig.jpg)

**Pare-feu UFW.** Politique par défaut « entrant refusé ». Autorisés depuis `192.168.10.0/24` : `22/tcp`, `53/udp` et `53/tcp`.

![UFW](captures/36_parefeu_ufw.jpg)

## 8. Problèmes rencontrés

| Problème | Cause | Solution |
|---|---|---|
| Binômes sur deux réseaux différents | Chaque machine prend l'adresse de son Wi-Fi | Réseau virtuel commun avec ZeroTier |
| « Unable to open file » au test de Kea | Le profil AppArmor de Kea bloquait la lecture | Profil passé en mode `complain` pour le diagnostic |
| `vncserver :1` déjà pris sur srv-web | Un serveur VNC hérité d'un TP précédent tournait déjà | Réutilisation du serveur existant (port 5902) |
| `poweroff` refusé | La session graphique ouverte bloquait l'arrêt | `systemctl poweroff -i` |

## 9. Points restant à compléter

- [ ] `sudo ufw status verbose` sur **srv-web** et sur **dhcp**
- [ ] `resolvectl status` sur client1 (DNS et domaine reçus de Kea)
- [ ] Résolution par ns2 pendant que ns1 est arrêté (test non encore documenté)
- [ ] **AppArmor** : remettre en mode normal le profil de Kea sur dhcp (`sudo aa-enforce /usr/sbin/kea-dhcp4`), et finaliser le profil de `dig` sur ns2 avec une lecture limitée et testée. Ne pas déclarer ce point terminé avant la vérification finale.
- [ ] Captures côté ns1 (Awa) : `named-checkzone`, cache, version masquée, journaux

## 10. Sécurité

- Aucune clé TSIG, aucun mot de passe et aucun secret ne doivent être publiés dans le dépôt.
- Le fichier de clé (`transfer.key`) reste privé et doit être exclu par le `.gitignore` du dépôt.
- Avant chaque publication, vérifier que les captures ne montrent aucun secret.
