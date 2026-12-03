# TP : Configuration et utilisation de VNC et noVNC

### Auteur: Oumou kalsoum Mbaye - Mbaye Thiang

## Partie 1 : Installation et configuration du serveur VNC

### 1. Mise à jour de la machine

On s’assure que le serveur est à jour.

![](images/vnc_novnc_pdf/01-mise-a-jour.png)

### 2. Installation du serveur VNC

On installe TigerVNC.

![](images/vnc_novnc_pdf/02-installation-tigervnc.png)

### 3. Configuration de l’environnement de bureau

![](images/vnc_novnc_pdf/04-installation-xfce.png)

![](images/vnc_novnc_pdf/06-installation-complementaire-xfce.png)

### 4. Initialisation du serveur VNC

Démarrons le serveur VNC pour créer une configuration initiale.

On configure un mot de passe.

Ici, notre numéro de port est le 5902.

![](images/vnc_novnc_pdf/03-mot-de-passe-et-port-vnc.png)

### 5. Arrêter le serveur pour configuration avancée

![](images/vnc_novnc_pdf/05-arret-serveur-vnc.png)

### 6. Personnaliser le fichier de configuration

On doit éditer le fichier de configuration du VNC pour spécifier l’environnement de bureau.

![](images/vnc_novnc_pdf/07-configuration-xstartup.png)

Puis on rend le fichier exécutable.

![](images/vnc_novnc_pdf/08-droit-execution-xstartup.png)

### 7. Relancer le serveur VNC

On démarre le serveur VNC pour appliquer les nouvelles configurations.

![](images/vnc_novnc_pdf/09-redemarrage-serveur-vnc.png)

## Partie 2 : Connexion depuis une machine cliente

### 1. Installation du client VNC sur la machine cliente

Sur la machine cliente, on installe TigerVNC Viewer.

![](images/vnc_novnc_pdf/10-installation-client-vnc.png)

### 2. Connexion au serveur VNC

Après avoir tapé le mot de passe, on arrive sur le visionneur Tiger.

![](images/vnc_novnc_pdf/11-lancement-client-vnc.png)

On voit que les interactions fonctionnent aussi correctement. On arrive à ouvrir le gestionnaire de fichiers et à lire une capture d’écran.

![](images/vnc_novnc_pdf/12-bureau-distant-vnc.jpeg)

## Partie 3 : Sécurisation de la connexion VNC avec un tunnel SSH

### 1. Configuration du tunnel SSH

Ici, il est question de sécuriser la connexion VNC, donc on va utiliser un tunnel SSH.

![](images/vnc_novnc_pdf/13-tunnel-ssh-vers-vnc.png)

### 2. Connexion au serveur VNC via le tunnel

![](images/vnc_novnc_pdf/14-connexion-vnc-via-tunnel.png)

### 3. Vérification du chiffrement

En consultant les journaux SSH, on voit que la connexion passe bien par SSH.

![](images/vnc_novnc_pdf/15-journaux-ssh.png)

## TP : Mise en place d’un accès noVNC pour le contrôle à distance via un navigateur web

### Étape 1 : Installation du serveur VNC et de noVNC

#### 1. Mise à jour du système

On fait un update et un upgrade.

![](images/vnc_novnc_pdf/16-mise-a-jour-pour-novnc.png)

#### 2. Installation du serveur VNC

Dans notre cas, on a déjà un serveur VNC installé et configuré. On va directement passer à la suite.

#### 3. Installation de noVNC

Clonons le dépôt noVNC depuis GitHub dans le répertoire `/opt/`.

![](images/vnc_novnc_pdf/17-installation-git.png)

![](images/vnc_novnc_pdf/18-clonage-novnc.png)

On va lister le contenu du répertoire noVNC.

![](images/vnc_novnc_pdf/19-contenu-du-depot-novnc.png)

#### 4. Installation de Websockify

On va passer par pip pour l’installer.

![](images/vnc_novnc_pdf/20-installation-websockify.png)

### Étape 2 : Configuration du serveur VNC

Comme dit précédemment, on a déjà un serveur VNC configuré, donc on va passer à l’étape suivante.

### Étape 3 : Lancer noVNC et configurer le service web

#### 1. Lancer Websockify pour le tunneling

Vu que Websockify est nécessaire pour établir une connexion entre le serveur VNC et le navigateur, on va le lancer.

![](images/vnc_novnc_pdf/21-lancement-novnc-websockify.png)

#### 2. Accéder à noVNC via le navigateur

Maintenant, on peut accéder à noVNC depuis notre navigateur.

![](images/vnc_novnc_pdf/22-page-novnc-navigateur.jpeg)

### Étape 5 : Sécuriser la connexion avec un tunnel SSH

Pour sécuriser la connexion, on va créer un tunnel SSH entre le client et le serveur.

![](images/vnc_novnc_pdf/23-session-novnc.jpeg)

Par rapport à la capture d’avant, on ne voit plus le « non sécurisé ».

### Étape 6 : Tests et vérification

#### 1. Connexion VNC

Connectons-nous à noVNC à partir d’un navigateur et testons les fonctionnalités.

![](images/vnc_novnc_pdf/24-test-notification-batterie.jpeg)

Toutes les fonctionnalités marchent. On nous montre même que le niveau de batterie est faible.

#### 2. Stabilité du service

En redémarrant la machine, les services VNC et noVNC ne démarrent pas automatiquement. Il faut retaper toutes les commandes pour pouvoir avoir le même résultat.

#### 3. Questions de réflexion

**Quelle est l’utilité de Websockify dans l’architecture de noVNC ?**

Ici, il joue le rôle de pont entre le navigateur et le protocole VNC. Normalement, un navigateur n’est pas capable d’ouvrir de socket TCP directement vers le port 5902 (celui de notre VNC). C’est Websockify qui va s’occuper de la traduction des requêtes que le navigateur envoie via noVNC, puis il les transmet sur le port 5902.

**Quelles sont les différences entre noVNC et les autres clients VNC standards ?**

L’utilisation d’un client standard nécessite l’utilisation d’un logiciel sur la machine cliente, alors que pour noVNC, on n’installe rien : tout fonctionne sur le navigateur. Mais les clients utilisent directement le protocole TCP/RFB et offrent de meilleures performances.

**Quels sont les avantages et inconvénients de l’utilisation de noVNC par rapport à une application VNC native ?**

Comme avantages : aucune installation n’est requise et c’est accessible de partout (PC, mobile, tablette) via un simple navigateur, et facile à partager via une URL.

Comme inconvénients : les performances sont plus faibles (la latence, pas de 3D/vidéo fluide). Il y a aussi moins de fonctionnalités avancées et la sécurité n’est pas chiffrée par défaut, donc il faut utiliser un tunnel SSH.
