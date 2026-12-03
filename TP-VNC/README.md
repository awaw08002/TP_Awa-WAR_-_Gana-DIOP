# TP 2 — Accès Web avec noVNC

Réalisé par : Gana Diop et Awa War

Classe : L3 GLSI A


[← TP VNC](../01-VNC/README.md) · [Accueil du projet](../README.md) · [Commandes](commandes.md) · [Questions de réflexion](reflexion.md)

## 1. Introduction

**noVNC** est un client VNC libre écrit en JavaScript, qui s'exécute dans un navigateur Web. Il affiche le bureau distant dans une page, sans installer de logiciel VNC sur le poste client.

Prérequis : le serveur TigerVNC et la session XFCE du [premier TP](../01-VNC/README.md), sur le display `:2` (port 5902).

## 2. Objectifs

- Comprendre l'accès VNC depuis un navigateur.
- Comprendre le rôle d'un proxy WebSocket.
- Installer et lancer noVNC.
- Protéger l'accès par un tunnel SSH.
- Automatiser le démarrage des services avec systemd.
- Vérifier leur fonctionnement après un redémarrage.

## 3. Architecture de fonctionnement

```text
Mac                      VM Ubuntu (192.168.64.2)
┌──────────┐  HTTP /     ┌─────────────┐  RFB / TCP   ┌──────────────────┐
│  Safari  │  WebSocket  │ Websockify  │  localhost   │ TigerVNC :2      │
│ (noVNC)  │ ──────────► │ port 6080   │ ───────────► │ port 5902 + XFCE │
└──────────┘             └─────────────┘              └──────────────────┘
```

1. Safari charge la page noVNC servie sur le port 6080.
2. Le code JavaScript ouvre une connexion WebSocket.
3. Websockify relaie les données vers le port TCP 5902.
4. TigerVNC renvoie l'image du bureau et reçoit les événements clavier et souris.

## 4. Différence entre VNC et noVNC

| Critère | VNC (client natif) | noVNC |
|---|---|---|
| Client | Application (TigerVNC Viewer) | Navigateur (Safari) |
| Installation côté client | Nécessaire | Aucune |
| Transport | RFB sur TCP | RFB encapsulé dans WebSocket |
| Intermédiaire | Aucun | Websockify |
| Port utilisé ici | 5902 | 6080 |

noVNC ne remplace pas le serveur VNC : il s'agit d'un autre type de client.

## 5. Websockify

Un navigateur ne peut pas ouvrir une connexion TCP arbitraire depuis une page Web, mais il sait utiliser WebSocket. **Websockify** fait la passerelle entre WebSocket et TCP. Il peut aussi servir les fichiers statiques de noVNC.

## 6. Installation de Git et Websockify

Sur la VM :

```bash
sudo apt install git websockify -y
```

![Installation de Git et Websockify](captures/01-installation-git-websockify.png)

La version de Websockify installée est la 0.13.0.

## 7. Clonage du dépôt officiel noVNC

```bash
cd /opt
sudo git clone https://github.com/novnc/noVNC.git
```

`/opt` accueille habituellement les logiciels installés hors du gestionnaire de paquets.

![Clonage de noVNC](captures/02-clonage-novnc.png)

Avant le clonage, un test a confirmé que `/opt/noVNC` n'existait pas.

## 8. Lancement du proxy

Le serveur VNC doit être actif (`vncserver -list`).

```bash
cd /opt/noVNC
./utils/novnc_proxy --vnc localhost:5902
```

Le script lance Websockify, qui écoute par défaut sur le port 6080 et relaie vers `localhost:5902`. Le terminal doit rester ouvert ; `Ctrl+C` arrête le proxy.

![Lancement du proxy](captures/03-lancement-proxy.png)

La sortie confirme que le proxy écoute sur le port 6080 et relaie vers `localhost:5902`. Elle indique aussi `No SSL/TLS support (no cert file)` : l'avertissement sur `self.pem` signifie qu'aucun certificat n'est configuré, donc que les échanges directs ne sont pas chiffrés.

## 9. Accès depuis Safari

Sur le Mac, ouvrir :

```text
http://192.168.64.2:6080/vnc.html
```

## 10. Connexion au bureau Ubuntu

1. Cliquer sur le bouton de connexion (*Connect*).
2. Saisir le mot de passe VNC.
3. Le bureau XFCE s'affiche dans Safari.

La connexion directe au port 6080 reste possible même si TigerVNC n'écoute que sur `localhost`, car Websockify s'exécute sur la VM elle-même.

## 11. Test du tunnel SSH

Sur le Mac :

```bash
ssh -L 6080:localhost:6080 ganadiop@192.168.64.2
```

En laissant ce terminal ouvert, accéder à :

```text
http://localhost:6080/vnc.html
```

Le trafic entre le Mac et la VM passe alors dans le canal SSH chiffré, bien que l'adresse commence par `http://`. Le tunnel ne ferme pas pour autant l'accès direct au port 6080, qui reste joignable tant que le proxy écoute sur le réseau.

![Tunnel SSH vers le port 6080](captures/06-tunnel-ssh-novnc.png)

Page d'accueil de noVNC, ouverte via `localhost` :

![Page d'accueil noVNC via le tunnel](captures/04-page-accueil-novnc.png)

Après connexion, le bureau Ubuntu s'affiche dans Safari :

![Bureau via le tunnel SSH](captures/07-bureau-via-tunnel-ssh.png)

## 12. Configuration des services systemd

systemd permet de lancer VNC et noVNC sans terminal ouvert.

### 12.1 Service VNC

Fichier `/etc/systemd/system/vncserver.service` :

```ini
[Unit]
Description=TigerVNC sur :2
After=network.target

[Service]
Type=forking
User=ganadiop
ExecStart=/usr/bin/vncserver :2
ExecStop=/usr/bin/vncserver -kill :2

[Install]
WantedBy=multi-user.target
```

| Directive | Rôle |
|---|---|
| `After=network.target` | Ordonne le démarrage après la mise en place du réseau. |
| `Type=forking` | Le processus lancé se détache en arrière-plan. |
| `User=ganadiop` | Exécute la session sans les droits root. |
| `ExecStart` / `ExecStop` | Démarre et arrête la session `:2`. |
| `WantedBy=multi-user.target` | Active le service au démarrage du système. |

### 12.2 Service noVNC

Fichier `/etc/systemd/system/novnc.service` :

```ini
[Unit]
Description=noVNC
After=vncserver.service

[Service]
User=ganadiop
ExecStart=/opt/noVNC/utils/novnc_proxy --vnc localhost:5902
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

`After=` fixe l'ordre de démarrage sans créer de dépendance obligatoire. `Restart=on-failure` relance le proxy en cas d'échec.

## 13. Activation du démarrage automatique

```bash
sudo systemctl daemon-reload
sudo systemctl enable vncserver novnc
sudo systemd-analyze verify /etc/systemd/system/vncserver.service /etc/systemd/system/novnc.service
```

Ces commandes rechargent la configuration, activent les services au démarrage et contrôlent la syntaxe des unités. `enable` ne les démarre pas immédiatement.

![Activation des services](captures/08-activation-services.png)

systemd a créé un lien symbolique pour chaque service dans `multi-user.target.wants`.

## 14. Redémarrage de la VM

```bash
sudo reboot
```

## 15. Vérification après redémarrage

```bash
sudo systemctl status vncserver novnc --no-pager
```

**Les deux services, `vncserver` et `novnc`, ont été observés à l'état `active (running)` après le redémarrage.**

![État après redémarrage](captures/09-services-apres-redemarrage.png)

La capture montre le début de la sortie, consacré à `vncserver` (`enabled`, `active (running)`) ; la partie relative à `novnc` se trouve plus bas et n'y apparaît pas.

On y voit aussi que le serveur lancé par le service utilise `-localhost=1` : le port 5902 n'accepte que les connexions locales à la VM. noVNC n'est pas gêné, puisque Websockify s'exécute sur la VM. Un client natif doit en revanche passer par le tunnel SSH.

## 16. Résultats obtenus

- Installation de Git et Websockify, puis clonage de noVNC.
- Accès au bureau Ubuntu depuis Safari.
- Mise en œuvre de l'accès par tunnel SSH.
- Création et activation des deux services systemd.
- Services `active (running)` après le redémarrage de la VM.

## 17. Conclusion

noVNC rend le bureau Ubuntu accessible depuis un navigateur grâce à Websockify, qui relie WebSocket et TCP. systemd automatise le démarrage, et SSH protège le transport. En dehors d'un environnement de TP, il faudrait ajouter HTTPS et restreindre l'accès aux ports exposés. Ces points sont développés dans les [questions de réflexion](reflexion.md).
