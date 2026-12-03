DGI-ESP
Licence 3 Génie Logiciel et Systèmes d'Information (L3GLSI)

Services Réseaux Avancés – Année 2026-2027
RAPPORT DE TRAVAUX PRATIQUES
Configuration et utilisation du protocole RDP (Remote Desktop Protocol) de manière sécurisée

Enseignant : Dr. GUEYE

Membres du groupe :

Awa WAR    

Gana DIOP

1. Introduction

Ce TP a pour objectif de configurer et d'utiliser le protocole RDP afin d'accéder à distance à une machine de façon sécurisée. Il couvre l'activation du Bureau à distance sur un serveur Windows, la connexion depuis un client Windows, la connexion depuis un client Linux avec Remmina et l'activation du serveur RDP intégré à VirtualBox.
RDP est un protocole propriétaire de Microsoft qui transmet l'affichage, le clavier et la souris entre un client et un serveur. Il utilise par défaut le port TCP 3389 (et UDP 3389).

3. Environnement de travail

Les deux membres du groupe étant à distance, l'ensemble du TP a été réalisé sur une seule machine physique, qui joue le rôle de serveur, avec une machine virtuelle Linux comme client.




4. Partie 1 : Activation du Bureau à distance sur le serveur Windows

3.1 Vérification de l'édition de Windows

Le Bureau à distance en tant que serveur n'est disponible que sur les éditions Pro, Enterprise et Education. Dans Paramètres > Système > Informations système, l'édition affichée est Windows 11 Professionnel : elle convient.


<img width="452" height="167" alt="Screenshot 2026-11-25 114218" src="https://github.com/user-attachments/assets/6eac45b3-dd21-44f1-a44f-6c626c4e3da7" />

Capture P1_01 : édition de Windows (Windows 11 Professionnel)

3.2 Activation du Bureau à distance

Dans Paramètres > Système > Bureau à distance, l'option a été activée (interrupteur sur « Activé ») et le nom du PC a été relevé.

<img width="451" height="202" alt="Screenshot 2026-11-25 114302" src="https://github.com/user-attachments/assets/1f2af351-b797-454a-adce-c9c6616927d5" />

Capture P1_02 : Bureau à distance activé avec le nom du PC

3.3 Relevé de l'adresse IP

La commande ipconfig a été exécutée dans l'invite de commandes. L'adresse IPv4 de la carte Wi-Fi est utilisée pour les connexions : 

<img width="707" height="119" alt="Screenshot 2026-12-02 234915" src="https://github.com/user-attachments/assets/177ab4c5-120c-43a1-960a-c4ef2053ccaf" />

Capture P1_03 : résultat de ipconfig (adresse IPv4 de la carte Wi-Fi)

3.4 Autorisation d'un utilisateur

Par défaut, seuls les administrateurs peuvent se connecter. Un compte local tprdp a été créé avec un mot de passe (Paramètres > Comptes > Autres utilisateurs, option « Ajouter un utilisateur sans compte Microsoft », en renseignant aussi les questions de sécurité). Il a ensuite été ajouté dans « Utilisateurs du Bureau à distance ».

<img width="947" height="521" alt="Screenshot 2026-11-25 114541" src="https://github.com/user-attachments/assets/a86905a7-0b24-4653-b513-c1729f67fa39" />
<img width="488" height="465" alt="Screenshot 2026-11-25 115744" src="https://github.com/user-attachments/assets/1216d228-1543-49da-bb0d-3d5b8266feb8" />
<img width="449" height="176" alt="Screenshot 2026-11-25 120103" src="https://github.com/user-attachments/assets/4dfdb027-43f6-4b15-b313-54c457a4860a" />
<img width="402" height="211" alt="Screenshot 2026-11-25 120337" src="https://github.com/user-attachments/assets/4adf8fc4-d57e-4343-a74a-baccc90236b1" />

Capture P1_04 : liste des utilisateurs du Bureau à distance contenant tprdp

3.5 Vérification du pare-feu

Dans le Pare-feu Windows Defender avec fonctions avancées de sécurité > Règles de trafic entrant, les règles « Bureau à distance – Mode utilisateur (TCP-In) » et « (UDP-In) » ont été vérifiées et sont activées. Le réseau Wi-Fi était classé « Public » : il peut être passé en « Privé » pour que la règle s'applique.

<img width="584" height="446" alt="Screenshot 2026-11-25 152100" src="https://github.com/user-attachments/assets/134ba26f-70f6-419f-9bdb-1645447fc180" />
<img width="515" height="36" alt="Screenshot 2026-11-25 153330" src="https://github.com/user-attachments/assets/63764f42-7a8a-464b-a4a2-905100f35fa5" />

Capture P1_05 : règles TCP-In et UDP-In du Bureau à distance activées

4. Partie 2 : Connexion depuis un client Windows

4.1 Ouverture de l'outil de connexion

La Connexion Bureau à distance a été lancée avec la commande mstsc (Windows + R). L'adresse ou le nom du serveur est saisi dans le champ « Ordinateur » et le nom d'utilisateur tprdp dans le champ prévu.

<img width="302" height="182" alt="Screenshot 2026-12-02 235253" src="https://github.com/user-attachments/assets/6aaf4a73-dcac-4fd1-880d-5ce77970c10d" />

Capture P2_01 : fenêtre mstsc avec l'adresse du serveur

4.3 Prise de contrôle du bureau distant

La connexion a été établie avec le compte tprdp. Le bureau distant s'affiche et il est possible d'y ouvrir des applications, des fichiers et des paramètres, par exemple le Bloc-notes ou la commande ipconfig.

![Bureau de tprdp](images/img_rdp.webp)

Capture P2_06 : bureau distant affiché

5. Partie 3 : Connexion depuis un client Linux (Remmina)

5.1 Installation de Remmina

Dans la machine virtuelle Ubuntu, Remmina et son module RDP ont été installés avec les commandes suivantes :
sudo apt update
sudo apt install remmina remmina-plugin-rdp


<img width="496" height="405" alt="Screenshot 2026-11-25 161719" src="https://github.com/user-attachments/assets/787088c8-3405-40cf-88aa-182a6dfa5bb4" />

Capture P3_01 : installation de Remmina

5.2 Test de connectivité

Avant de se connecter, la connectivité a été testée par un ping depuis la machine virtuelle (réseau en mode NAT) vers l'adresse IP du PC.

<img width="753" height="230" alt="Screenshot 2026-12-02 224640" src="https://github.com/user-attachments/assets/7568d106-2950-49d0-9a2b-634192d24bd6" />

Capture P3_02 : ping réussi de la VM vers le PC

5.3 Configuration de la connexion
Une nouvelle connexion a été crée dans Remmina avec le protocole RDP, l'adresse IP du PC dans le champ Serveur (et non le nom d'utilisateur), le nom d'utilisateur tprdp et son mot de passe.

<img width="926" height="484" alt="Screenshot 2026-12-02 162545" src="https://github.com/user-attachments/assets/0ce307d9-356f-4107-b82c-1fa9ce328540" />

Capture P3_03 : configuration de la connexion Remmina (mot de passe masqué)

5.4 Connexion et certificat
Lors de la connexion, Windows a signalé qu'un autre utilisateur était connecté et que sa session serait déconnectée. Après acceptation, le bureau de tprdp s'est affiché.

<img width="930" height="466" alt="Screenshot 2026-11-25 185340" src="https://github.com/user-attachments/assets/feb02b83-b021-4bc7-9c32-79f1c2762ae6" />

Capture P3_04 : message « Un autre utilisateur est actuellement connecté »

5.5 Test dans la session distante
La commande ipconfig a été exécutée dans un terminal de la session distante (invite C:\Users\tprdp>), ce qui prouve que la prise de contrôle fonctionne.

![Bureau de tprdp](images/img_rdp.webp)
![Bureau de tprdp](images/img-rdp2.webp)

Capture P3_06 : commande ipconfig exécutée dans la session tprdp

6. Partie 4 : Activation de RDP sous VirtualBox

6.1 Configuration du serveur RDP de la machine virtuelle

Machine virtuelle éteinte, dans Configuration > Affichage > Bureau à distance, l'option « Activer le serveur » a été cochée. Le port 3390 a été choisi car le port 3389 est déjà utilisé par le Bureau à distance de Windows. La méthode d'authentification est « Externe » (identifiants du compte Windows de l'hôte), plus sûre que « Nulle » (aucune authentification). L'Extension Pack de VirtualBox est installé.

<img width="604" height="389" alt="Screenshot 2026-12-02 174038" src="https://github.com/user-attachments/assets/611e9873-e617-423f-9061-0ee8b05a04e6" />

Capture P4_01 : paramètres Bureau à distance de la VM (serveur activé, port, authentification)

6.2 Ouverture du port et vérification

Une règle de pare-feu a été ajoutée dans un terminal administrateur :
netsh advfirewall firewall add rule name="VBox RDP" dir=in action=allow protocol=TCP localport=3390
La VM démarrée, la commande netstat -an | findstr 3390 affiche le port 3390 à l'état LISTENING (IPv4 et IPv6), ce qui confirme que le serveur RDP de la VM est actif.

<img width="845" height="58" alt="Screenshot 2026-12-02 230918" src="https://github.com/user-attachments/assets/e11a5375-c473-4b05-aa8e-edfdb63ce792" />

Capture P4_02 : résultat de netstat montrant le port 3390 en LISTENING

6.3 Connexion à la machine virtuelle

Depuis mstsc, la connexion se fait vers l'adresse de la machine hôte suivie du port (127.0.0.1:3390 ou 192.168.1.12:3390), et non vers l'adresse de la VM. Un avertissement de certificat est affiché car le certificat est auto-signé.

<img width="494" height="388" alt="Screenshot 2026-12-02 175750" src="https://github.com/user-attachments/assets/968733d0-a468-4170-bf47-93093ebf7ece" />

Capture P4_04 : mstsc avec l'adresse et le port 3390

<img width="317" height="350" alt="Screenshot 2026-12-02 175404" src="https://github.com/user-attachments/assets/ab4ef032-8182-4a89-8dde-e6fc14bc5e27" />

Capture P4_05 : avertissement de certificat

La connexion à la machine virtuelle est établie : le bureau Ubuntu s'affiche dans la fenêtre de connexion distante.

<img width="959" height="504" alt="Screenshot 2026-12-02 234229" src="https://github.com/user-attachments/assets/e3a3a197-0cd5-4885-bc54-4b9abe1e1cae" />

Capture P4_06 : bureau Ubuntu affiché dans la fenêtre de connexion

6.4 Manipulation dans la machine virtuelle
Une fois connecté, la commande ip a a été exécutée dans un terminal d'Ubuntu pour montrer que la VM répond.

<img width="581" height="461" alt="Screenshot 2026-12-02 234743" src="https://github.com/user-attachments/assets/310046b0-1212-423b-998e-a662b3dd1e81" />

Capture P4_07 : commande ip a dans la VM Ubuntu

8. Analyse de sécurité

Ne jamais exposer le port 3389 directement sur Internet : il est une cible fréquente d'attaques par force brute.
Passer par un VPN pour atteindre le serveur depuis l'extérieur.
Utiliser des mots de passe robustes et limiter la liste des utilisateurs autorisés au strict nécessaire.
Les comptes sans mot de passe sont refusés par Windows pour les connexions distantes, ce qui est un comportement de sécurité voulu.
L'authentification « Nulle » de VirtualBox laisse l'accès libre à la VM : elle est à éviter, on préfère « Externe ».
Les avertissements de certificat sont normaux avec un certificat auto-signé, mais il faut vérifier la machine avant d'accepter.
Garder Windows à jour et limiter le profil réseau « Public ».

10. Conclusion

Ce TP a permis de mettre en place un accès à distance avec RDP : activation du serveur sur Windows, gestion des utilisateurs et du pare-feu, connexion depuis un client Windows et un client Linux, puis exposition d'une machine virtuelle via le serveur RDP de VirtualBox. Il a aussi montré l'importance de la sécurité (VPN, mots de passe, choix de l'authentification, ports) et des vérifications réseau (adresse IP, ping, état des ports) avant de diagnostiquer un échec de connexion.
