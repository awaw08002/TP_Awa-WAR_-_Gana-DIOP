# Commandes — TP VNC

[← Documentation du TP VNC](README.md) · [Accueil du projet](../README.md)

## Vérification préalable (Mac)

```bash
ping -c 4 192.168.64.2
```
Teste la connectivité avec la VM.

## Sur la VM Ubuntu

### 1. Installation

```bash
ip a
```
Affiche les interfaces et adresses IP.

```bash
sudo apt update && sudo apt upgrade -y
```
Actualise la liste des paquets puis met le système à jour.

```bash
sudo apt install openssh-server
```
Installe le serveur SSH.

```bash
sudo apt install tigervnc-standalone-server
```
Installe le serveur TigerVNC.

```bash
sudo apt install xfce4 xfce4-goodies dbus-x11
```
Installe XFCE, ses utilitaires et le support D-Bus pour X11.

### 2. Configuration

```bash
mkdir -p ~/.config/tigervnc
nano ~/.config/tigervnc/xstartup
```
Crée le répertoire puis édite le script de démarrage ([contenu](README.md#7-configuration-du-fichier-xstartup)).

```bash
chmod +x ~/.config/tigervnc/xstartup
```
Rend le script exécutable.

```bash
cat ~/.config/tigervnc/xstartup
```
Affiche le contenu du script.

```bash
vncpasswd
```
Modifie le mot de passe VNC (saisie masquée). Sa création initiale a été demandée au premier lancement de `vncserver :2`.

### 3. Démarrage et vérification

```bash
vncserver :2
```
Démarre une session sur le display `:2` (port 5902).

```bash
vncserver -list
```
Liste les sessions actives.

```bash
ss -ltn
```
Affiche les ports TCP en écoute (`-l` écoute, `-t` TCP, `-n` format numérique).

### 4. Gestion de la session

```bash
vncserver -kill :2
```
Arrête la session `:2`.

```bash
vncserver :2 -localhost no
```
Variante de démarrage autorisant la connexion directe depuis le réseau (réseau de confiance uniquement).

## Sur le Mac

### 5. Connexion directe

Dans TigerVNC Viewer :

```text
192.168.64.2:2
```

### 6. Tunnel SSH

```bash
ssh -L 5902:localhost:5902 ganadiop@192.168.64.2
```
Redirige le port 5902 du Mac vers le port 5902 de la VM. Laisser le terminal ouvert, puis se connecter dans TigerVNC Viewer à :

```text
localhost:5902
```

## Sur la VM Ubuntu

### 7. Journaux

```bash
sudo tail -n 20 /var/log/auth.log
```
Affiche les 20 dernières lignes du journal d'authentification.
