# TP 1 — Accès à distance avec VNC

[← Accueil du projet](../README.md) · [Liste des commandes](commandes.md) · [TP noVNC →](../02-noVNC/README.md)

## 1. Présentation

**VNC** (*Virtual Network Computing*) permet d'afficher et de contrôler à distance le bureau graphique d'une machine. Il repose sur le protocole **RFB** (*Remote Framebuffer*) : le serveur transmet les zones d'écran modifiées, et le client lui renvoie les événements du clavier et de la souris.

Dans ce TP, un MacBook pilote le bureau d'une machine virtuelle Ubuntu.

## 2. Objectifs pédagogiques

- Comprendre le modèle client-serveur appliqué à l'affichage distant.
- Installer et configurer un serveur VNC sous Linux.
- Associer un environnement graphique à une session VNC.
- Comprendre la relation entre display et port TCP.
- Sécuriser l'accès par un tunnel SSH.
- Consulter les journaux d'authentification.

## 3. Architecture client-serveur

```text
MacBook Air M1 (client)                     VM Ubuntu (serveur) — 192.168.64.2
┌──────────────────────┐   RFB / TCP 5902   ┌─────────────────────────┐
│ TigerVNC Viewer      │ ─────────────────► │ TigerVNC, display :2    │
└──────────────────────┘                    │ Session XFCE            │
                                            └─────────────────────────┘
```

Par convention, le port VNC vaut **5900 + numéro du display**. Le display `:2` correspond donc au port **5902**.

## 4. TigerVNC

TigerVNC est une implémentation libre de VNC. Sous Linux, son serveur crée un **bureau virtuel** indépendant de la session affichée sur l'écran de la machine. Il comprend :

- le serveur, lancé avec la commande `vncserver` ;
- l'outil `vncpasswd` pour définir le mot de passe d'accès ;
- le client **TigerVNC Viewer**, utilisé ici sur macOS.

## 5. XFCE

XFCE est un environnement de bureau léger. Sa faible consommation de mémoire et de processeur, ainsi que son interface sobre, le rendent adapté à une machine virtuelle et à un affichage distant. Le paquet `dbus-x11` fournit `dbus-launch`, qui ouvre le bus de session D-Bus nécessaire aux applications du bureau.

## 6. Installation des composants

### Vérification du réseau

Sur la VM, `ip a` montre que l'interface `enp0s1` porte l'adresse `192.168.64.2/24` :

```bash
ip a
```

![Adresse IP de la VM](captures/00a-adresse-ip.png)

Depuis le Mac, les 4 paquets envoyés ont reçu une réponse (0 % de perte, temps moyen d'environ 2,9 ms) :

```bash
ping -c 4 192.168.64.2
```

![Test ping depuis le Mac](captures/00b-test-ping.png)

### Mise à jour du système

Les commandes suivantes s'exécutent sur la VM Ubuntu.

```bash
sudo apt update && sudo apt upgrade -y
```

![Mise à jour du système](captures/00c-mise-a-jour.png)

### 6.1 Serveur SSH

```bash
sudo apt install openssh-server
```

OpenSSH permet l'administration à distance et la création du tunnel chiffré (port 22).

L'état du service peut être contrôlé avec la commande suivante, qui doit indiquer `active (running)` ou, s'il est activé à la demande, un socket SSH à l'écoute :

```bash
systemctl status ssh --no-pager
```

### 6.2 Serveur TigerVNC

```bash
sudo apt install tigervnc-standalone-server
```

Les paquets TigerVNC installés peuvent être listés avec :

```bash
apt list --installed 'tigervnc*'
```

### 6.3 Environnement XFCE

```bash
sudo apt install xfce4 xfce4-goodies dbus-x11
```

![Installation de XFCE](captures/03-installation-xfce.png)

## 7. Configuration du fichier `xstartup`

Le script `xstartup` est exécuté au démarrage de la session VNC : il détermine l'environnement graphique à lancer. Sur cette installation, il se trouve dans `~/.config/tigervnc/`.

```bash
mkdir -p ~/.config/tigervnc
nano ~/.config/tigervnc/xstartup
```

Configuration utilisée :

```bash
#!/bin/bash
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
xrdb $HOME/.Xresources
exec dbus-launch --exit-with-session startxfce4
```

| Ligne | Rôle |
|---|---|
| `unset SESSION_MANAGER` | Évite de réutiliser le gestionnaire d'une autre session. |
| `unset DBUS_SESSION_BUS_ADDRESS` | Évite de réutiliser un bus D-Bus existant. |
| `xrdb $HOME/.Xresources` | Charge les préférences X de l'utilisateur, si le fichier existe. |
| `exec dbus-launch ... startxfce4` | Lance XFCE avec son propre bus et lie la session VNC à celle de XFCE. |

La dernière ligne remplace un premier essai avec `startxfce4 &`, qui lançait XFCE en arrière-plan et laissait le script se terminer aussitôt.

Le script doit être exécutable, et son contenu peut être relu :

```bash
chmod +x ~/.config/tigervnc/xstartup
cat ~/.config/tigervnc/xstartup
```

![Contenu du fichier xstartup](captures/04-configuration-xstartup.png)

## 8. Création du mot de passe VNC

Au premier lancement de `vncserver :2`, TigerVNC a demandé la création du mot de passe. La saisie est masquée. Un second mot de passe, en **lecture seule** (*view-only*), a également été défini : il permet de voir le bureau sans le contrôler.

L'authentification VNC classique n'utilise que 8 caractères au maximum : TigerVNC a refusé les saisies plus longues. Ce mot de passe est distinct de celui du compte Ubuntu. Il est stocké dans `/home/ganadiop/.config/tigervnc/passwd` sous une forme obfusquée, qui n'est pas un chiffrement robuste.

Pour le modifier ultérieurement :

```bash
vncpasswd
```

![Création du mot de passe et premier démarrage](captures/05-creation-mot-de-passe-vnc.png)

## 9. Démarrage du serveur

La commande s'exécute avec l'utilisateur `ganadiop`, **sans `sudo`**.

```bash
vncserver :2
vncserver -list
```

La première crée la session sur le display `:2` ; la seconde liste les sessions actives.

La [capture précédente](captures/05-creation-mot-de-passe-vnc.png) montre le démarrage : serveur `ganadiop-vm:2`, port `5902`, display `:2`.

Vérification du port en écoute :

```bash
ss -ltn
```

La présence du port `5902` à l'état `LISTEN` indique que le serveur attend des connexions. L'adresse locale précise leur portée :

| Adresse d'écoute | Connexions acceptées |
|---|---|
| `127.0.0.1:5902` ou `[::1]:5902` | Depuis la VM uniquement (ou par tunnel SSH) |
| `0.0.0.0:5902` | Depuis le réseau |

Pour arrêter la session :

```bash
vncserver -kill :2
```

## 10. Connexion depuis macOS

1. Ouvrir **TigerVNC Viewer** sur le Mac.
2. Saisir l'adresse du serveur : `192.168.64.2:2` (display `:2`, soit le port 5902).
3. Valider, puis saisir le mot de passe VNC.

![Saisie de l'adresse dans TigerVNC Viewer](captures/08-connexion-client-mac.png)

## 11. Test de connexion directe

La connexion directe vise la VM sans passer par SSH. Le bureau distant s'est affiché dans la fenêtre `ganadiop-vm:2 (ganadiop) - TigerVNC`.

![Bureau distant](captures/09-bureau-distant-vnc.png)

Une connexion directe suppose que le serveur écoute sur le réseau. TigerVNC n'écoute souvent que sur l'interface locale ; l'option `-localhost no` permet de l'ouvrir au réseau :

```bash
vncserver :2 -localhost no
```

Cette option expose le port : elle ne convient qu'à un réseau de confiance.

La session lancée ensuite par le service systemd du [TP noVNC](../02-noVNC/README.md) utilise `-localhost=1` : elle n'accepte pas la connexion directe.

## 12. Tunnel SSH

Le trafic VNC n'est pas nécessairement chiffré. Le tunnel SSH le transporte dans une connexion chiffrée. La commande s'exécute **sur le Mac** :

```bash
ssh -L 5902:localhost:5902 ganadiop@192.168.64.2
```

| Élément | Signification |
|---|---|
| `-L` | Redirection d'un port local |
| `5902` (premier) | Port ouvert sur le Mac |
| `localhost:5902` | Destination vue depuis la VM |
| `ganadiop@192.168.64.2` | Compte et adresse du serveur SSH |

```text
TigerVNC Viewer → localhost:5902 (Mac) ══ SSH, port 22 ══► VM → localhost:5902
```

Test :

1. Lancer la commande et s'authentifier avec le compte Ubuntu.
2. Laisser ce terminal ouvert.
3. Dans TigerVNC Viewer, se connecter à `localhost:5902`.
4. Saisir le mot de passe VNC.

Ici, `localhost` désigne le Mac dans TigerVNC Viewer : SSH relaie la connexion jusqu'à la VM. Le client peut encore signaler une connexion VNC non chiffrée, car le chiffrement est assuré par SSH, à un niveau inférieur.

![Tunnel SSH](captures/10-tunnel-ssh-vnc.png)

**Remarque sur cette capture :** le titre de la fenêtre montre la commande `ssh -L` lancée depuis le Mac. La commande visible à l'écran est un second lancement, effectué depuis la VM (invite `ganadiop@ganadiop-vm`). Il échoue avec `Address already in use`, car le port 5902 de la VM est déjà occupé. Le tunnel doit être créé une seule fois, depuis un terminal du Mac.

![Adresse localhost:5902](captures/11a-adresse-localhost.png)

![Bureau distant via le tunnel](captures/11-connexion-vnc-ssh.png)

## 13. Journaux d'authentification

```bash
sudo tail -n 20 /var/log/auth.log
```

Cette commande affiche les 20 dernières lignes du journal d'authentification. On y recherche notamment les entrées `sshd` (connexion acceptée ou refusée, utilisateur, adresse source, ouverture de session) et les usages de `sudo`.

Ce fichier trace l'authentification **SSH**, pas la saisie du mot de passe VNC. Les événements VNC figurent dans le journal de TigerVNC, situé dans son répertoire de configuration (fichier `.log`).

![Journaux d'authentification](captures/12-journaux-authentification.png)

Événements observés le 25/11/2026 (heures UTC) :

| Heure | Événement |
|---|---|
| 15:51:02 | Échec de mot de passe SSH depuis `192.168.64.1` (le Mac) |
| 15:52:09 | Connexion SSH acceptée depuis `192.168.64.1`, session ouverte |
| 15:53:46 | Connexion SSH acceptée depuis `192.168.64.2` (la VM vers elle-même) |
| 16:04:34 | Usage de `sudo` pour lire le journal |

## 14. Résultats obtenus

Les manipulations du TP ont été réalisées avec succès :

- installation d'OpenSSH, de TigerVNC et de XFCE ;
- configuration de la session et du mot de passe VNC ;
- démarrage du serveur sur le display `:2` (port 5902) ;
- accès au bureau Ubuntu depuis macOS avec TigerVNC Viewer ;
- mise en œuvre du tunnel SSH ;
- consultation des journaux d'authentification.

## 15. Conclusion

Ce TP a mis en pratique l'accès graphique à distance selon le modèle client-serveur : le lien entre display et port, le rôle du script de démarrage et l'intérêt de SSH pour protéger un protocole qui ne doit pas être exposé tel quel. La [seconde partie](../02-noVNC/README.md) rend ce même bureau accessible depuis un navigateur.
