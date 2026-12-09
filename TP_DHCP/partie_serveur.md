# Partie serveur : Kea DHCPv4

**Réalisée par :** Awa

**Environnement :** Ubuntu 26.04, Kea 3.0.3, MySQL 8.4

Le serveur et le client étant à distance, les deux machines sont reliées par un tunnel VXLAN qui passe dans Tailscale. Le serveur a l'adresse **192.168.50.1/24** sur l'interface `vxlan0`, et Kea n'écoute que sur cette interface.

---

## 1. Installation et configuration de Kea

Nous avons installé le paquet `kea-dhcp4-server`, puis configuré le fichier `/etc/kea/kea-dhcp4.conf` avec :
- un subnet **192.168.50.0/24** ;
- un pool d'adresses de **192.168.50.100 à 192.168.50.150** ;
- une réservation qui attribue toujours **192.168.50.10** à la MAC **02:00:00:aa:bb:01** (le client). Elle est placée hors du pool pour éviter qu'un autre client ne reçoive cette adresse ;
- une durée de bail courte (600 s) pour observer facilement les renouvellements.
<img width="941" height="428" alt="Screenshot 2026-12-09 174123" src="https://github.com/user-attachments/assets/0817f83c-0d17-4349-9b87-5fe22950ec20" />
<img width="932" height="285" alt="Screenshot 2026-12-09 174551" src="https://github.com/user-attachments/assets/0e27860e-67c1-4644-a2e4-216b77984bf5" />



---

## 2. Validation de la syntaxe et redémarrage

Avant de redémarrer le service, nous avons vérifié la configuration avec `kea-dhcp4 -t`. Kea confirme que le subnet est chargé et qu'il écoute sur `vxlan0`. Nous avons ensuite redémarré le service et vérifié qu'il est bien actif.

<img width="932" height="353" alt="Screenshot 2026-12-09 192920" src="https://github.com/user-attachments/assets/181e844d-eaea-47cf-a08f-0972d8f2a447" />
<img width="941" height="440" alt="Screenshot 2026-12-09 192937" src="https://github.com/user-attachments/assets/959011c1-85b4-415d-bfc6-388e69f17bc7" />


---

## 3. Cycle DORA vu par le serveur

Pendant que le client demandait une adresse, nous avons suivi les logs de Kea en direct. On y retrouve les 4 étapes de l'échange :
- **Discover** : le client cherche un serveur, en broadcast ;
- **Offer** : le serveur propose 192.168.50.10 ;
- **Request** : le client accepte cette offre ;
- **Ack** : le serveur confirme le bail pour 600 secondes.

Les 4 messages ont le même identifiant de transaction, ce qui montre qu'ils font partie du même échange.

<img width="943" height="146" alt="image" src="https://github.com/user-attachments/assets/68752f70-98d1-47df-b6a9-5919a5fd44f8" />


---

## 4. Vérification de la réservation

Le client a renouvelé sa demande plusieurs fois : la MAC réservée a obtenu **192.168.50.10 à chaque fois**. Pour comparer, une MAC non réservée (02:00:00:aa:bb:02) a reçu **192.168.50.100**, la première adresse du pool.

Les logs montrent aussi des renouvellements automatiques toutes les ~300 secondes, envoyés directement au serveur (en unicast).

<img width="943" height="146" alt="Screenshot 2026-12-09 231812" src="https://github.com/user-attachments/assets/a191ff7e-4302-4f43-8364-e91444ccdaff" />


<img width="936" height="65" alt="image" src="https://github.com/user-attachments/assets/a31d199e-407f-48e6-b59b-8b8f75f131b0" />


---

## 5. Stockage des baux dans MySQL et API REST

Nous avons créé une base MySQL `kea`, puis initialisé ses tables avec `kea-admin db-init`.

<img width="938" height="330" alt="Screenshot 2026-12-09 193320" src="https://github.com/user-attachments/assets/f2bbb5a7-2159-4027-88a7-2b2efbb20b69" />


Nous avons ensuite modifié la configuration de Kea pour enregistrer les baux dans MySQL au lieu d'un fichier. Depuis Kea 3.0, cela passe par le chargement de deux modules (hooks) : l'un pour MySQL, l'autre pour les commandes de gestion des baux utilisées par l'API.

<img width="938" height="146" alt="image" src="https://github.com/user-attachments/assets/5cf2d95c-8f4a-4c96-b31b-49060df2d92d" />


Après une nouvelle demande du client, le bail apparaît dans la table `lease4` de MySQL (en haut de la capture). Nous avons ensuite interrogé l'API REST de Kea avec la commande `lease4-get-all` (en bas de la capture) : elle renvoie le même bail que MySQL, avec la même adresse IP (192.168.50.10), la même MAC (02:00:00:aa:bb:01) et le même nom d'hôte. Le champ `"result": 0` indique que la requête a réussi.

<img width="937" height="425" alt="Screenshot 2026-12-09 195919" src="https://github.com/user-attachments/assets/91731e81-ecb0-4b66-b233-25c01aba2fbe" />


---

## Conclusion

Le serveur Kea distribue correctement des adresses, applique la réservation par MAC, enregistre ses baux dans MySQL et permet de les consulter via son API REST.
