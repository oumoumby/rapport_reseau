# TP : Configuration et utilisation de Remote Desktop Protocol (RDP)

### Auteur: Oumou kalsoum Mbaye - Mbaye Thiang

## Introduction

Ce TP a pour but de configurer et d’utiliser le protocole RDP (Remote Desktop Protocol) afin d’accéder à un ordinateur à distance. Nous avons d’abord activé le Bureau à distance sur une machine Windows 11 Professionnel, puis nous nous y sommes connectés depuis un client Windows et un client Linux (Remmina). Enfin, nous avons testé l’accès à une machine virtuelle Ubuntu sous VirtualBox. Ce rapport présente les étapes réalisées et les captures d’écran correspondantes.

## Partie 1 : Activer le Bureau à distance sur le serveur Windows

### 1. Vérification de la version de Windows

Dans les informations système, on voit que la machine fonctionne sous Windows 11 Professionnel.

![Informations système indiquant Windows 11 Professionnel](images/rdp/01-version-windows.png)

### 2. Activer le Bureau à distance

Dans les paramètres du Bureau à distance, on active l’option correspondante.

![Activation du Bureau à distance dans les paramètres Windows](images/rdp/02-activation-rdp.png)

L’adresse IP de la machine serveur est `172.20.10.4`. C’est cette adresse que nous utiliserons pour nous connecter.

### 3. Configurer l’accès des utilisateurs

On vérifie que le compte qui sera utilisé pour la connexion est autorisé à accéder au Bureau à distance.

![Liste des utilisateurs autorisés à se connecter à distance](images/rdp/03-utilisateurs-autorises.png)

### 4. Vérifier le pare-feu

Dans les applications autorisées par le Pare-feu Windows Defender, les cases « Bureau à distance » et « Bureau à distance (WebSocket) » sont cochées pour les réseaux privés et publics. Cela permet aux connexions RDP de passer à travers le pare-feu.

![Règles du pare-feu autorisant le Bureau à distance](images/rdp/04-pare-feu.png)

## Partie 2 : Connexion au serveur RDP depuis un client Windows

### 1. Ouvrir l’outil de connexion

On lance « Connexion Bureau à distance » depuis la recherche Windows, ou avec la commande `mstsc`.

![Fenêtre de Connexion Bureau à distance](images/rdp/05-lancer-client-windows.png)

### 2. Saisir les informations de connexion

Dans le champ « Ordinateur », on entre l’adresse IP du serveur (`172.20.10.4`), puis on clique sur « Connexion ».

![Saisie de l’adresse IP du serveur RDP](images/rdp/06-adresse-serveur.png)

Un avertissement apparaît, car le certificat du serveur, au nom de HP, n’est pas délivré par une autorité de confiance. Dans le cadre du TP, on accepte le certificat en cliquant sur « Oui ».

![Avertissement concernant le certificat du serveur Windows](images/rdp/07-certificat-windows.png)

Windows demande ensuite le nom d’utilisateur et le mot de passe d’un compte autorisé sur le serveur.

![Saisie des identifiants du compte autorisé](images/rdp/08-identifiants-windows.png)

### 3. Gérer les options de connexion

En cliquant sur « Afficher les options », on accède à plusieurs réglages. L’onglet « Affichage » permet de choisir la taille de l’écran et la profondeur de couleur.

![Options d’affichage de la session RDP](images/rdp/09-options-affichage.png)

L’onglet « Ressources locales » permet de partager des éléments de la machine locale avec la session distante, comme les imprimantes et le presse-papiers.

![Options de partage des ressources locales](images/rdp/10-ressources-locales.png)

L’onglet « Expérience » permet d’adapter la qualité de la connexion au débit disponible. Ici, la qualité est détectée automatiquement.

![Options de l’onglet Expérience](images/rdp/11-options-experience.png)

### 4. Prendre le contrôle à distance

Une fois connecté, on accède au bureau de la machine distante. Pour tester, nous avons ouvert le rapport Word du TP sur la machine distante et écrit le message « Bonjour oumou ».

![Rapport Word ouvert dans la session distante](images/rdp/12-session-distante.jpg)

Le message apparaît bien dans le fichier Word de la machine serveur, ce qui confirme que l’on contrôle cette machine à distance.

![Message de test visible dans le rapport Word](images/rdp/13-message-confirme.png)

## Partie 3 : Connexion au serveur RDP depuis un client Linux

### 1. Installer un client RDP

Sur Ubuntu, on installe Remmina et son plugin RDP avec les commandes suivantes :

```bash
sudo apt update
sudo apt install remmina remmina-plugin-rdp
```

Dans notre cas, les deux paquets étaient déjà installés dans leur version la plus récente, donc rien de nouveau n’a été installé.

![Installation et vérification des paquets Remmina](images/rdp/14-installation-remmina.png)

### 2. Lancer Remmina et configurer la connexion

On ouvre Remmina et on crée une nouvelle connexion. On choisit le protocole RDP, on indique l’adresse du serveur Windows (`172.20.10.4`) ainsi que le nom d’utilisateur et le mot de passe, puis on clique sur « Enregistrer et se connecter ».

![Configuration d’une connexion RDP dans Remmina](images/rdp/15-configuration-remmina.png)

Remmina affiche ensuite les détails du certificat du serveur et demande si on veut l’accepter. On clique sur « Oui ».

![Confirmation du certificat du serveur dans Remmina](images/rdp/16-certificat-remmina.png)

### 3. Tester la connexion

La connexion s’établit et on obtient une session sur la machine Windows depuis Ubuntu. Pour le vérifier, on a lancé la commande `whoami` dans PowerShell. Elle renvoie `hp\hp`, ce qui confirme que l’on est connecté avec le compte du serveur.

![Résultat de la commande whoami dans la session distante](images/rdp/17-verification-whoami.png)

## Partie 4 : Activer le service RDP sous VirtualBox pour accéder à une machine virtuelle

VirtualBox peut aussi offrir un accès distant aux machines virtuelles via RDP. Dans la configuration de la machine virtuelle Ubuntu, on coche « Activer le serveur ». Le port est `3389`, la méthode de sécurité est TLS et la méthode d’authentification est « Aucune ».

![Configuration du serveur Bureau à distance de la machine virtuelle](images/rdp/18-configuration-virtualbox.png)

On valide, puis on démarre la machine. Pour se connecter depuis Windows, on utilise Connexion Bureau à distance avec l’adresse `192.168.1.71`.

![Saisie de l’adresse de la machine virtuelle dans Connexion Bureau à distance](images/rdp/19-connexion-vm.png)

Comme pour les tests précédents, un avertissement concernant le certificat s’affiche. On continue en cliquant sur « Oui ».

![Avertissement concernant le certificat de la machine virtuelle](images/rdp/20-certificat-vm.png)

On arrive ensuite sur l’écran de connexion xrdp de la machine `oumou-VirtualBox`. On choisit la session Xorg, puis on saisit le nom d’utilisateur et le mot de passe.

![Écran de connexion xrdp de la machine virtuelle](images/rdp/21-connexion-xrdp.png)

Une fois authentifié, le bureau Ubuntu de la machine virtuelle s’affiche dans la fenêtre Bureau à distance. On y voit le terminal avec les commandes lancées.

![Bureau Ubuntu de la machine virtuelle accessible à distance](images/rdp/22-bureau-ubuntu.jpg)

## Conclusion

Ce TP nous a permis de configurer le Bureau à distance sur Windows 11 Professionnel et de nous y connecter depuis un client Windows, puis depuis un client Linux avec Remmina. Nous avons aussi testé l’accès à distance à une machine virtuelle Ubuntu.
