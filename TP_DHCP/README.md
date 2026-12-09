# TP DHCP : serveur Kea

Mise en place d'un serveur DHCP **ISC Kea** (version 3.0.3) sur Ubuntu, réalisée en binôme et à distance.

- **Serveur** : Awa (Kea DHCPv4, MySQL, API REST)
- **Client** : Gana (dhclient, Wireshark)

## Objectifs

1. Installer `kea-dhcp4-server` et configurer un subnet, un pool d'adresses et une réservation par adresse MAC
2. Valider la configuration (`kea-dhcp4 -t`) et redémarrer le service
3. Observer le cycle DORA (Discover, Offer, Request, Ack) avec Wireshark
4. Vérifier que le client réservé reçoit toujours la même adresse
5. Stocker les baux dans MySQL (`kea-admin db-init`) et les consulter via l'API REST (`lease4-get-all`)

## Architecture

Le DHCP fonctionne par broadcast, et ce broadcast ne traverse pas un VPN de niveau 3 comme Tailscale.
Nous avons donc relié nos deux machines par un **tunnel VXLAN qui passe dans Tailscale**, pour obtenir un réseau local virtuel commun.

| Élément     | Valeur                                    |
| ---------   | ------------------------------------------ 
| Réseau      | 192.168.50.0/24 (interface `vxlan0`)      |
| Serveur     | 192.168.50.1                              |
| Pool        | 192.168.50.100 à 192.168.50.150           |
| Réservation | MAC `02:00:00:aa:bb:01` → 192.168.50.10   |

## Résultats

- Cycle DORA complet observé côté client (Wireshark) et côté serveur (logs Kea), avec le même identifiant de transaction
- La MAC réservée obtient systématiquement 192.168.50.10, alors qu'une MAC non réservée reçoit 192.168.50.100 (pool)
- Les renouvellements (DHCPREQUEST en unicast) ont lieu toutes les ~300 s, ce qui correspond au `renew-timer`
- Après la bascule vers MySQL, le bail apparaît à l'identique dans la table `lease4` et dans la réponse de l'API REST

## Contenu du dossier

- `partie_serveur.md` : installation et configuration de Kea, validation, bascule vers MySQL, interrogation de l'API REST, avec les commandes et les captures côté serveur
- `partie_client.md` : création du tunnel, demandes d'adresse avec `dhclient`, analyse du cycle DORA dans Wireshark et vérification de la réservation, avec les captures côté client

## Contenu du dossier

- `kea-dhcp4.conf` : configuration finale du serveur (mot de passe masqué)
- `captures/` : captures d'écran (Wireshark, logs, MySQL, API)
