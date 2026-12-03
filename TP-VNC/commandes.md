# Commandes — TP noVNC

[← Documentation du TP noVNC](README.md) · [Accueil du projet](../README.md) · [Questions de réflexion](reflexion.md)

## 1. Installation (VM)

```bash
sudo apt install git websockify -y
```
Installe Git et Websockify ; `-y` confirme automatiquement l'installation.

```bash
cd /opt
sudo git clone https://github.com/novnc/noVNC.git
```
Clone le dépôt officiel de noVNC dans `/opt/noVNC`.

## 2. Lancement manuel (VM)

```bash
cd /opt/noVNC
./utils/novnc_proxy --vnc localhost:5902
```
Lance le proxy sur le port 6080 et le relie au serveur VNC.

## 3. Accès direct (Safari)

```text
http://192.168.64.2:6080/vnc.html
```

## 4. Accès par tunnel SSH (Mac)

```bash
ssh -L 6080:localhost:6080 ganadiop@192.168.64.2
```
Redirige le port 6080 du Mac vers celui de la VM. Laisser le terminal ouvert, puis ouvrir :

```text
http://localhost:6080/vnc.html
```

## 5. Services systemd (VM)

### Création des fichiers

```bash
sudo nano /etc/systemd/system/vncserver.service
```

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

```bash
sudo nano /etc/systemd/system/novnc.service
```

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

### Activation

```bash
sudo systemctl daemon-reload
```
Recharge la configuration de systemd.

```bash
sudo systemctl enable vncserver novnc
```
Active les deux services au démarrage.

```bash
sudo systemd-analyze verify /etc/systemd/system/vncserver.service /etc/systemd/system/novnc.service
```
Vérifie la validité des fichiers d'unité.

```bash
sudo reboot
```
Redémarre la VM.

### Vérification après redémarrage

```bash
sudo systemctl status vncserver novnc --no-pager
```
Affiche l'état des services sans pagination. Les deux ont été observés `active (running)`.
