# Rapport de TP : DNS BIND9, côté serveur (ns1)

**Auteur :** Awa

**Groupe :** 10

**Domaine :** groupe10.lab

**Réseau :** 192.168.10.0/24

**Date :** 16 décembre 2026

## 1. Objectif

L'objectif de ce TP est de mettre en place un service DNS complet avec BIND9 pour le domaine `groupe10.lab`. Ce rapport présente la partie serveur, c'est-à-dire la configuration du serveur primaire **ns1** :

- un cache récursif réservé au réseau local ;
- une zone directe et une zone inverse ;
- le transfert des zones vers le serveur secondaire ns2 ;
- la sécurisation du service (clé TSIG, version masquée, pare-feu, journaux).

La configuration de ns2, de Kea, de srv-web et de client1 est présentée dans le rapport de mon binôme.

## 2. Architecture

| Machine | Adresse IP | Rôle |
|---|---|---|
| ns1 | 192.168.10.10 | DNS primaire et cache récursif |
| ns2 | 192.168.10.11 | DNS secondaire |
| dhcp | 192.168.10.5 | Serveur DHCP Kea |
| srv-web | 192.168.10.20 | SSH et noVNC |
| client1 | Attribuée par DHCP | Machine de test |

Les machines sont des VM Ubuntu reliées entre elles par un réseau virtuel ZeroTier.

## 3. Cache récursif

Un serveur récursif cherche la réponse à la place du client, puis la garde en mémoire. Si la même question est posée à nouveau, la réponse vient directement du cache.

### Installation
<img width="926" height="389" alt="Screenshot 2026-12-16 103223" src="https://github.com/user-attachments/assets/7ed2b99c-64f4-4f11-b2ae-ab73098ff4c3" />
<img width="932" height="377" alt="Screenshot 2026-12-16 103238" src="https://github.com/user-attachments/assets/30868835-85b9-4454-8268-6c92da4d1e43" />



### Configuration

<img width="911" height="263" alt="Screenshot 2026-12-16 103846" src="https://github.com/user-attachments/assets/f01bce49-a587-4fb3-8582-f1092b786a9e" />

```

- `acl "lan"` définit les adresses autorisées à utiliser le serveur.
- `allow-query` et `allow-recursion` réservent le service au réseau local.
- `forwarders` indique les serveurs auxquels ns1 transmet les requêtes qu'il ne connaît pas.
- `forward only` oblige ns1 à toujours passer par ces redirecteurs.

### Vérification et redémarrage

<img width="926" height="347" alt="Screenshot 2026-12-16 104017" src="https://github.com/user-attachments/assets/85a9faca-d7af-4536-91bd-fc7f4daa01da" />


### Test du cache

La même requête est lancée deux fois :

<img width="743" height="89" alt="Screenshot 2026-12-16 104654" src="https://github.com/user-attachments/assets/98605528-ecec-4ff0-8177-2ca3941a6139" />


La première requête prend 854 ms, car ns1 interroge un redirecteur. La seconde prend 0 ms, car la réponse est déjà dans le cache.

## 4. Zone directe

La zone directe associe des noms à des adresses IP.

### Déclaration de la zone

Dans `/etc/bind/named.conf.local` :

```
<img width="926" height="248" alt="Screenshot 2026-12-16 104917" src="https://github.com/user-attachments/assets/73220a9c-d624-46aa-90fd-e4ee0112610b" />

```

`allow-transfer` autorise seulement ns2 à copier la zone. `notify` et `also-notify` permettent de prévenir ns2 à chaque modification.

### Fichier de zone

Fichier `/etc/bind/db.groupe10.lab` :

```
<img width="929" height="324" alt="Screenshot 2026-12-16 105024" src="https://github.com/user-attachments/assets/9c0501a4-b380-4e9d-b0d7-9f82821bb228" />

```

| Type | Rôle |
|---|---|
| SOA | Paramètres de la zone, dont le numéro de série (serial) |
| NS | Serveurs de noms de la zone |
| A | Associe un nom à une adresse IPv4 |
| CNAME | Alias vers un autre nom |
| MX | Serveur de messagerie |
| TXT | Texte libre, ici une règle SPF |

### Validation

<img width="841" height="97" alt="Screenshot 2026-12-16 105254" src="https://github.com/user-attachments/assets/4003b460-657a-4064-b031-7dbcb2a4c8f5" />


### Tests

Enregistrement A :

<img width="929" height="359" alt="Screenshot 2026-12-16 105343" src="https://github.com/user-attachments/assets/893a1414-7be2-43df-a7f5-0f5445581213" />



Enregistrements NS :

```bash
dig @192.168.10.10 groupe10.lab NS
```

**Capture : dig NS**
<img width="932" height="365" alt="Screenshot 2026-12-16 105951" src="https://github.com/user-attachments/assets/5c6d9996-12b4-48a4-969d-702589e343da" />



Enregistrement MX :

```bash
dig @192.168.10.10 groupe10.lab MX
```

**Capture : dig MX**

<img width="917" height="338" alt="Screenshot 2026-12-16 110006" src="https://github.com/user-attachments/assets/53e8168c-c16e-4e32-a79a-33454c08c5a9" />


Enregistrement TXT :

```bash
dig @192.168.10.10 groupe10.lab TXT
```

**Capture : dig TXT**

<img width="923" height="299" alt="Screenshot 2026-12-16 110019" src="https://github.com/user-attachments/assets/b847edbd-362c-484d-a772-96143f81fc46" />


Alias `ssh` :

```bash
dig @192.168.10.10 ssh.groupe10.lab
```

**Capture : dig ssh**
<img width="929" height="320" alt="Screenshot 2026-12-16 110032" src="https://github.com/user-attachments/assets/1984b669-f2e2-4a51-9a29-a76a015d3d77" />



Alias `novnc` :

```bash
dig @192.168.10.10 novnc.groupe10.lab
```

**Capture : dig novnc**

<img width="926" height="331" alt="Screenshot 2026-12-16 110048" src="https://github.com/user-attachments/assets/5d0c3a48-9fb1-430e-ac41-ef655f33c605" />


Toutes les réponses ont le statut `NOERROR`. Le drapeau `aa` montre que ns1 fait autorité sur la zone. Les alias `ssh` et `novnc` mènent bien à `srv-web`, à l'adresse 192.168.10.20.

## 5. Zone inverse

La zone inverse associe une adresse IP à un nom, avec des enregistrements PTR. Son nom s'écrit avec les octets du réseau à l'envers : `10.168.192.in-addr.arpa`.

### Déclaration de la zone

Dans `/etc/bind/named.conf.local` :

```
<img width="928" height="311" alt="Screenshot 2026-12-16 131459" src="https://github.com/user-attachments/assets/dda3d253-dbb2-4a16-a040-a8025f4313da" />

```

### Fichier de zone

Fichier `/etc/bind/db.192.168.10` :

```
<img width="929" height="272" alt="Screenshot 2026-12-16 131613" src="https://github.com/user-attachments/assets/c1dd46d2-e86b-40f9-b1ec-c7d53bd08409" />

```

Le nombre à gauche est le dernier octet de l'adresse IP.

### Validation et tests

```
<img width="763" height="70" alt="Screenshot 2026-12-16 132105" src="https://github.com/user-attachments/assets/660ba600-67fa-4396-acd3-b90710688021" />

```




**Capture : dig -x**

<img width="719" height="322" alt="Screenshot 2026-12-16 132113" src="https://github.com/user-attachments/assets/15fb5c4f-049c-4262-8350-04d3ae116f2c" />


L'adresse 192.168.10.20 renvoie bien `srv-web.groupe10.lab.` et 192.168.10.10 renvoie `ns1.groupe10.lab.`

## 6. Échanges avec le serveur secondaire

### Propagation d'une modification

Un enregistrement de test est ajouté dans `/etc/bind/db.groupe10.lab` :

```
test    IN A     192.168.10.99
<img width="928" height="311" alt="Screenshot 2026-12-16 192820" src="https://github.com/user-attachments/assets/9d8b97ab-57be-45e2-98ab-3ea26c4e8d0f" />

```

Le serial est augmenté à chaque modification, car c'est lui qui indique à ns2 qu'une nouvelle version existe. Il passe de `2026121601` à `2026121602`, puis à `2026121603` pour un second essai.

```bash
sudo named-checkzone groupe10.lab /etc/bind/db.groupe10.lab
sudo rndc reload
sudo journalctl -u named -n 20
```

**Capture : journal de ns1 avec le notify et le transfert vers ns2**

<img width="925" height="311" alt="Screenshot 2026-12-16 210726" src="https://github.com/user-attachments/assets/838897b6-bdeb-41a6-84e6-3c5c21b02651" />


Le journal montre que ns1 charge le serial `2026121603`, prévient ns2, puis lui transfère la zone deux secondes plus tard.

### Refus d'un transfert demandé par client1

Depuis client1, une copie complète de la zone est demandée :

```bash
dig @192.168.10.10 groupe10.lab AXFR
```

**Capture : zone transfer denied dans le journal de ns1**



La demande venant de 192.168.10.100 (client1) est refusée, car seul ns2 est autorisé à copier la zone.

### Arrêt du serveur primaire

```bash
sudo systemctl stop named
<img width="377" height="22" alt="Screenshot 2026-12-17 000549" src="https://github.com/user-attachments/assets/c023deb4-732b-481b-b7a0-bd3ccd7b97c2" />

```

Pendant l'arrêt de ns1, client1 arrive toujours à trouver `srv-web` grâce à ns2. Le serveur secondaire assure donc la continuité du service. ns1 est ensuite redémarré :

```bash
sudo systemctl start named
<img width="388" height="68" alt="Screenshot 2026-12-17 000645" src="https://github.com/user-attachments/assets/9caa9f55-7765-466b-a8e4-bb1949af6766" />

```

**Capture : résolution réussie avec ns1 arrêté**



## 7. Sécurisation

### Clé TSIG

TSIG authentifie les échanges entre ns1 et ns2 avec un secret partagé. L'adresse IP ne suffit plus : il faut posséder la clé pour copier la zone.

Création de la clé :

```bash
sudo tsig-keygen -a hmac-sha256 transfer-key | sudo tee /etc/bind/transfer.key
sudo chown root:bind /etc/bind/transfer.key
sudo chmod 640 /etc/bind/transfer.key

<img width="625" height="95" alt="Screenshot 2026-12-17 000731" src="https://github.com/user-attachments/assets/14801e5d-2baf-49b5-be45-cc0938268c42" />

```

La clé est envoyée à ns2 avec `scp`, qui chiffre la copie :

```bash
sudo scp /etc/bind/transfer.key ganadiop@192.168.10.11:/tmp/
<img width="926" height="116" alt="Screenshot 2026-12-17 000815" src="https://github.com/user-attachments/assets/f4094193-0bfc-4543-ac2a-806db23ef566" />

```

Nouvelle configuration dans `/etc/bind/named.conf.local` :

```
include "/etc/bind/transfer.key";

zone "groupe10.lab" {
    type master;
    file "/etc/bind/db.groupe10.lab";
    allow-transfer { key transfer-key; };
    also-notify { 192.168.10.11; };
    notify yes;
};

zone "10.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/db.192.168.10";
    allow-transfer { key transfer-key; };
    also-notify { 192.168.10.11; };
    notify yes;
};

<img width="926" height="327" alt="Screenshot 2026-12-16 230204" src="https://github.com/user-attachments/assets/72079dac-d3da-460e-8957-0da509c2c952" />

```

```bash
sudo named-checkconf && sudo systemctl restart named
```

Test sans la clé, puis avec la clé :

```bash
dig @192.168.10.10 groupe10.lab AXFR
sudo dig @192.168.10.10 groupe10.lab AXFR -k /etc/bind/transfer.key
```

**Capture : transfert refusé sans la clé**



**Capture : transfert réussi avec la clé**



Sans la clé, le transfert est refusé. Avec la clé, la zone est transmise.

### Version de BIND masquée

L'option `version "none";` évite de donner à un attaquant la version exacte du serveur.

```bash
dig @192.168.10.10 version.bind chaos txt
<img width="929" height="329" alt="Screenshot 2026-12-16 231935" src="https://github.com/user-attachments/assets/78162988-2e6c-4298-b3f0-38f4cebc13a5" />

```

### Pare-feu

Le DNS utilise le port 53 en UDP pour les requêtes courantes, et en TCP pour les réponses longues et les transferts de zone. Les deux sont donc ouverts, uniquement pour le réseau local. Le port 22 est aussi ouvert pour l'administration en SSH.

```bash
sudo ufw allow from 192.168.10.0/24 to any port 22 proto tcp
sudo ufw allow from 192.168.10.0/24 to any port 53 proto udp
sudo ufw allow from 192.168.10.0/24 to any port 53 proto tcp
sudo ufw enable
sudo ufw status verbose
```

**Capture : état du pare-feu**

<img width="774" height="280" alt="Screenshot 2026-12-16 233048" src="https://github.com/user-attachments/assets/b8d900b4-1789-4da9-87db-b11c317fa649" />


Le pare-feu est actif. Les connexions entrantes sont bloquées par défaut, sauf celles du réseau local vers les ports 22 et 53.

### Journaux

Les événements du serveur sont enregistrés dans un fichier dédié. Bloc ajouté à la fin de `/etc/bind/named.conf.options` :

```
logging {
    channel dns_log {
        file "/var/log/named/named.log" versions 3 size 5m;
        severity info;
        print-time yes;
        print-severity yes;
        print-category yes;
    };
    category default { dns_log; };
    category queries { dns_log; };
    category xfer-out { dns_log; };
    category xfer-in { dns_log; };
    category security { dns_log; };
};

<img width="929" height="362" alt="Screenshot 2026-12-16 232209" src="https://github.com/user-attachments/assets/f77b1625-8591-4b44-902c-f2ab52b54ce5" />

```

```bash
sudo mkdir -p /var/log/named
sudo chown bind:bind /var/log/named
sudo named-checkconf && sudo systemctl restart named
sudo rndc querylog on

<img width="476" height="73" alt="Screenshot 2026-12-17 001259" src="https://github.com/user-attachments/assets/6d35bb57-9b5c-442c-b53d-76a26f963c2b" />

```

Demandes refusées :

```bash
sudo grep -i "denied" /var/log/named/named.log

<img width="925" height="44" alt="Screenshot 2026-12-17 001336" src="https://github.com/user-attachments/assets/19dec1fe-099d-4f6e-8938-d0208d97b645" />

```


Transferts de zone :

```bash
sudo grep -i "transfer of" /var/log/named/named.log

<img width="926" height="121" alt="Screenshot 2026-12-17 001412" src="https://github.com/user-attachments/assets/d32f9f0b-5faa-4e3a-a29a-2c3e62e02f70" />

```

**Capture : transferts de zone**



Dernières requêtes reçues :

```bash
sudo grep -i "query:" /var/log/named/named.log | tail

<img width="925" height="155" alt="image" src="https://github.com/user-attachments/assets/69591ada-edde-42e1-b618-9dda7090257a" />

```

**Capture : dernières requêtes**



Les journaux permettent de distinguer les demandes refusées, les transferts réussis vers ns2 et les requêtes normales des clients.

## 8. Conclusion

Le serveur ns1 résout les noms du domaine `groupe10.lab` dans les deux sens et garde en cache les réponses venant d'Internet. Il transmet automatiquement ses modifications à ns2, qui prend le relais lorsque ns1 est arrêté.

Le service est aussi protégé : il est réservé au réseau local, les transferts exigent une clé TSIG, la version de BIND est masquée, le pare-feu limite les accès et les journaux gardent une trace de l'activité.
