UNIVERSITÉ CHEIKH ANTA DIOP DE DAKAR

École Supérieure Polytechnique – DGI-ESP

Licence 3 Génie Logiciel et Systèmes d’Information (L3 GLSIA)

Année universitaire 2026-2027

Services Réseaux Avancés

# RAPPORT DE TP

Mise en place de VNC et de noVNC

Contrôle à distance via un navigateur web

Réalisé par

Moussa AW

Faye Cheikh SOW

Enseignant

Dr. GUEYE

## 1. Introduction

VNC (Virtual Network Computing) permet de voir et de contrôler l’environnement graphique d’une machine distante grâce au protocole RFB. Les clients VNC classiques demandent d’installer un logiciel sur le poste de l’utilisateur. noVNC supprime cette contrainte : c’est un client VNC écrit en HTML5 et JavaScript, qui s’exécute directement dans un navigateur web.

Ce TP a pour objectif de mettre en place un accès graphique à une machine Linux depuis un navigateur. Nous avons travaillé en cinq étapes : l’installation du serveur TigerVNC et de l’environnement de bureau XFCE, le lancement d’une session VNC, l’installation de noVNC et de websockify, la sécurisation de l’accès par un tunnel SSH, puis les tests et la réponse aux questions de réflexion.

## 2. Environnement de travail

|  | Serveur | Client |
| --- | --- | --- |
| Système | Ubuntu 22.04.5 LTS (Linux 6.8.0-149) | Windows (PowerShell) |
| Nom de la machine | baidy | Poste de l’utilisateur fatim |
| Utilisateur | baidy | fatim |
| Logiciels | TigerVNC 1.12.0, XFCE 4.16, Git 2.34.1, noVNC, websockify 0.13.0 | Client OpenSSH de Windows, navigateur web |
| Accès | SSH via 127.0.0.1, port 2222 (redirection de port) | Tunnel SSH vers le port 6080 |

Le serveur est joint depuis le poste Windows par l’adresse 127.0.0.1 sur le port 2222, qui est redirigé vers le service SSH de la machine. Toutes les commandes de ce rapport sont exécutées sur le serveur, sauf la commande de tunnel, lancée depuis PowerShell.

## 3. Installation du serveur VNC et de XFCE

### 3.1 Installation de TigerVNC

Nous avons installé le serveur TigerVNC, qui fournit la commande vncserver et le serveur graphique virtuel Xtigervnc :

```bash
sudo apt install -y tigervnc-standalone-server
```

Le paquet était déjà installé dans sa dernière version (1.12.0+dfsg-4ubuntu0.22.04.1) : aucune mise à jour n’a été nécessaire. Le message final concerne d’anciens paquets du noyau devenus inutiles, qu’on pourrait supprimer avec sudo apt autoremove.

*Figure 1 : Installation de tigervnc-standalone-server (déjà installé)*
![Figure 1](captures/1.png)

### 3.2 Installation de l’environnement de bureau XFCE

Un serveur VNC a besoin d’un environnement de bureau à afficher. Nous avons choisi XFCE, léger et bien adapté à une session distante :

```bash
sudo apt install -y xfce4 xfce4-goodies
```

Là encore, xfce4 (version 4.16) et xfce4-goodies (version 4.14.0) étaient déjà à jour, ce qui confirme que l’environnement graphique était prêt à l’emploi.

*Figure 2 : Installation de xfce4 et xfce4-goodies (déjà à jour)*
![Figure 2](captures/2.png)

## 4. Session VNC

### 4.1 Lancement du serveur sur le display :2

Le TP propose de lancer la session sur le display :1. Celui-ci était déjà occupé sur notre machine ; nous avons donc utilisé le display :2. Le port TCP d’un serveur VNC est égal à 5900 plus le numéro du display, ce qui donne ici le port 5902.

```bash
vncserver :2
```

La commande a nettoyé un ancien fichier PID (« stale pidfile »), reste d’une session précédente sur le même display, puis a démarré le serveur « baidy:2 (baidy) » sur le port 5902. Elle indique aussi le fichier du mot de passe VNC (/home/baidy/.vnc/passwd) et la commande xtigervncviewer permettant de s’y connecter.

*Figure 3 : Lancement de vncserver :2 sur le port 5902*
![Figure 3](captures/3.png)

### 4.2 Arrêt du serveur et configuration de xstartup

Pour configurer le démarrage du bureau, il faut d’abord arrêter la session :

```bash
vncserver -kill :2
```

Le processus Xtigervnc (PID 2237) ne répondait plus, il a donc été arrêté avec le signal SIGKILL. Les verrous X11 laissés dans /tmp (/tmp/.X2-lock et /tmp/.X11-unix/X2) ont été supprimés, ce qui libère le display pour un nouveau lancement.

*Figure 4 : Arrêt de la session VNC :2 avec vncserver -kill*
![Figure 4](captures/4.png)

Le fichier ~/.vnc/xstartup indique à VNC quel bureau lancer. Comme demandé dans le TP, il contient les lignes suivantes, et il doit être exécutable :

```bash
#!/bin/bash
xrdb $HOME/.Xresources
startxfce4 &
```

```bash
chmod +x ~/.vnc/xstartup
```

La session a ensuite été relancée avec vncserver :2 pour appliquer cette configuration.

## 5. Installation de noVNC

### 5.1 Installation de Git

noVNC est distribué sur GitHub ; il faut donc Git pour le récupérer :

```bash
sudo apt install git -y
```

Trois paquets ont été installés : git, git-man et liberror-perl (version 1:2.34.1-1ubuntu1.18 pour Git), soit environ 4 Mo téléchargés et 21 Mo d’espace disque utilisé.

*Figure 5 : Installation de Git (git, git-man et liberror-perl)*
![Figure 5](captures/5.png)

### 5.2 Clonage du dépôt noVNC

Nous avons cloné le dépôt dans le dossier /opt, avec sudo car ce dossier appartient à root :

```bash
cd /opt
sudo git clone https://github.com/novnc/noVNC.git
```

Le dépôt (13 947 objets, 10,69 Mio) a été téléchargé et les différences résolues à 100 %. Le dossier /opt/noVNC contient désormais la page vnc.html et les scripts du client web.

*Figure 6 : Clonage du dépôt noVNC dans /opt*
![Figure 6](captures/6.png)

### 5.3 Installation de websockify

Websockify est nécessaire pour relier le navigateur au serveur VNC (voir la question 1 de la partie 8). Il s’installe avec pip :

```bash
sudo pip3 install websockify
```

La version 0.13.0 a été installée avec ses dépendances (jwcrypto, numpy, redis, cryptography…). Pip a signalé qu’il ne remplaçait pas la version système de cryptography, située dans /usr/lib/python3/dist-packages, ce qui évite de perturber les paquets du système. Il avertit aussi qu’utiliser pip en root est déconseillé et qu’un environnement virtuel serait préférable ; pour ce TP, l’installation globale suffit.

*Figure 7 : Installation de websockify 0.13.0 avec pip3*
![Figure 7](captures/7.png)

### 5.4 Lancement de noVNC

noVNC se lance avec le script novnc_proxy, en lui indiquant le port du serveur VNC. Comme notre session est sur le display :2, le port à utiliser est 5902 (et non 5901 comme dans l’énoncé) :

```bash
cd /opt/noVNC
./utils/novnc_proxy --vnc localhost:5902
```

Le script démarre un serveur web et un proxy WebSocket sur le port 6080 : il sert les fichiers de noVNC et relaie les connexions vers le port 5902 du serveur VNC. Cette commande doit rester active tant qu’on veut utiliser noVNC.

## 6. Tunnel SSH

noVNC fonctionne ici sans SSL/TLS : le trafic entre le navigateur et le port 6080 ne serait donc pas chiffré. Pour le protéger, nous avons créé un tunnel SSH depuis le poste Windows :

```bash
ssh -L 6080:localhost:6080 -p 2222 baidy@127.0.0.1
```

L’option -L 6080:localhost:6080 redirige le port 6080 du client vers le port 6080 du serveur, à l’intérieur de la connexion SSH chiffrée. L’option -p 2222 précise le port SSH utilisé, et l’adresse 127.0.0.1 correspond à la redirection de port vers le serveur. La connexion s’est établie : le message d’accueil d’Ubuntu 22.04.5 LTS (noyau 6.8.0-149) s’affiche et l’invite devient baidy@baidy.

*Figure 8 : Ouverture du tunnel SSH vers le port 6080*
![Figure 8](captures/8.png)

## 7. Tests et vérification

### 7.1 Connexion depuis le navigateur

Tant que le tunnel reste ouvert, noVNC est accessible depuis le navigateur du poste Windows à l’adresse :

```bash
http://localhost:6080/vnc.html
```

La page de noVNC s’est chargée et nous avons obtenu le bureau XFCE du serveur directement dans l’onglet, sans installer de client VNC.

*Figure 9 : Page noVNC (vnc.html) chargée dans le navigateur*
![Figure 9](captures/9.png)

### 7.2 Utilisation du bureau distant

Le bureau XFCE est pleinement utilisable : on y voit le menu Applications, les icônes Corbeille, Système de fichiers et Répertoire personnel, ainsi que la barre d’outils en bas de l’écran (terminal, gestionnaire de fichiers, navigateur, recherche). Le fond d’écran porte la mascotte de XFCE, la souris.

*Figure 10 : Bureau XFCE distant affiché dans noVNC*
![Figure 10](captures/10.png)

*Figure 11 : Utilisation du bureau XFCE distant*
![Figure 11](captures/11.png)

### 7.3 Stabilité du service : redémarrage

Pour tester la stabilité, nous avons redémarré le serveur :

```bash
sudo reboot
```

Le serveur a coupé la connexion (« Connection to 127.0.0.1 closed by remote host »), et le tunnel SSH est tombé avec elle. Dans notre configuration, vncserver et novnc_proxy sont lancés à la main : aucun service système ne les relance au démarrage. Après un redémarrage, il faut donc relancer la session VNC, noVNC, puis recréer le tunnel. Pour automatiser ce démarrage, on peut créer des services systemd (un pour vncserver, un pour novnc_proxy) et les activer avec systemctl enable.

*Figure 12 : Redémarrage du serveur et fermeture du tunnel SSH*
![Figure 12](captures/12.png)

## 8. Questions de réflexion

### 8.1 Quelle est l’utilité de websockify dans l’architecture de noVNC ?

Un serveur VNC parle le protocole RFB sur une connexion TCP classique, alors qu’un navigateur ne peut pas ouvrir de connexion TCP brute : il ne sait communiquer qu’en HTTP et en WebSocket. Websockify joue le rôle de traducteur entre les deux. Il reçoit les connexions WebSocket du navigateur et les convertit en connexions TCP vers le serveur VNC, et inversement. Dans notre cas, le script novnc_proxy s’appuie sur websockify, qui sert aussi les fichiers statiques de noVNC. La chaîne complète est la suivante :

```text
Navigateur (noVNC)  <-- WebSocket :6080 -->  websockify  <-- TCP :5902 -->  Xtigervnc
```

Sans websockify, le client JavaScript de noVNC ne pourrait pas joindre le serveur VNC.

### 8.2 Quelles sont les différences entre noVNC et les autres clients VNC standards ?

Les clients standards (RealVNC Viewer, TigerVNC Viewer, Remmina) sont des applications natives : il faut les installer sur chaque poste, puis ils se connectent directement au port TCP du serveur (5900 + numéro du display). noVNC est un client web : il n’y a rien à installer, car il se charge dans le navigateur depuis le serveur. Il passe par websockify et se connecte à un port HTTP/WebSocket (ici 6080) au lieu du port VNC. Il fonctionne sur tout appareil doté d’un navigateur moderne (Windows, Linux, macOS, tablette), alors que chaque client natif dépend du système d’exploitation. En contrepartie, les clients natifs offrent en général davantage de fonctions (transfert de fichiers, options de chiffrement, réglages de qualité), et noVNC reste plus basique.

### 8.3 Quels sont les avantages et inconvénients de noVNC par rapport à une application VNC native ?

Avantages de noVNC :

- Aucune installation sur le poste client : un navigateur suffit.
- Multiplateforme : même accès depuis n’importe quel système ou appareil.
- Déploiement simple : une seule installation sur le serveur, et un simple lien à partager.
- Pratique derrière un pare-feu qui laisse passer le web, car il n’utilise qu’un seul port HTTP.

Inconvénients de noVNC :

- Une couche supplémentaire (websockify) à installer et à maintenir.
- Performances souvent un peu inférieures à celles d’un client natif (affichage, fluidité), car tout passe par le navigateur.
- Moins de fonctionnalités avancées (transfert de fichiers, réglages fins).
- Sans HTTPS ni tunnel SSH, le trafic n’est pas chiffré : la sécurité demande un effort de configuration supplémentaire, comme nous l’avons fait à la partie 6.

## 9. Remarques sur la sécurité

Chiffrement : le proxy noVNC est lancé sans certificat (« No SSL/TLS support »). Le tunnel SSH est donc indispensable pour que les échanges ne circulent pas en clair sur le réseau.

Exposition des ports : il vaut mieux ne pas ouvrir directement les ports 5902 et 6080 sur le réseau, mais passer uniquement par SSH.

Mot de passe VNC : le mot de passe de type VncAuth est limité à 8 caractères ; il constitue une protection faible s’il est utilisé seul.

Pip en root : installer websockify avec sudo pip3 mélange les paquets Python du système et ceux de pip ; un environnement virtuel serait plus propre.

## 10. Conclusion

Ce TP nous a permis de mettre en place une solution de contrôle à distance accessible depuis un navigateur : installation de TigerVNC et de XFCE, lancement d’une session VNC sur le display :2 (le :1 étant occupé), installation de noVNC avec websockify, puis connexion à travers un tunnel SSH. Nous avons vu que noVNC supprime le besoin d’un client lourd et fonctionne sur tous les systèmes, mais qu’il demande de soigner la sécurité et le démarrage automatique des services. Combiné à SSH, il offre une solution pratique, sécurisée et multiplateforme pour administrer une machine à distance.

