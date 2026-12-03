# TP : Mise en place du protocole SSH

### Auteur: Oumou kalsoum Mbaye - Mbaye Thiang

Objectif : comprendre comment utiliser SSH pour accéder à une machine distante de façon sécurisée : toutes les données échangées entre les deux machines sont chiffrées.

Pour ce TP, le serveur est une machine virtuelle VirtualBox sous Ubuntu 26.04.1 LTS, nommée oumou-VirtualBox, joignable à l’adresse 192.168.1.53 avec le compte oumou. Le client est un poste Windows du même réseau local, d’adresse 192.168.1.104.

## 1. Installation de SSH :

SSH permet de se connecter à une autre machine et de lui envoyer des commandes, avec des échanges chiffrés. Pour cela, le serveur SSH doit être installé et démarré sur la machine à joindre. Ici, il était déjà installé sur notre machine Ubuntu, donc on n’a pas eu à l’installer. On a seulement vérifié qu’il fonctionnait avec la commande `sudo systemctl status ssh`.

![](images/ssh/01-etat-service-ssh.png)

Sur la capture, « active (running) » veut dire que le service est en marche, et « enabled » qu’il se lance tout seul au démarrage de la machine. Dans les dernières lignes, « Server listening on 0.0.0.0 port 22 » indique que le serveur attend les connexions sur le port 22.

On vérifie ensuite que ce port est bien ouvert avec `netstat -anp | grep -w 22`. Un port est comme une porte d’entrée de la machine : chaque service utilise la sienne. Ici, le port 22 est à l’état LISTEN, c’est-à-dire ouvert et prêt à recevoir des connexions. La colonne des processus est vide parce que la commande n’a pas été lancée en administrateur, ce qui n’est pas gênant ici.

![](images/ssh/02-port-22.png)

## 2. Connexion SSH depuis le client :

Pour se connecter au serveur, il faut d’abord connaître son adresse IP. La commande `ip a` affiche les adresses de la machine. Celle qui nous intéresse est 192.168.1.53.

![](images/ssh/03-adresse-ip-serveur.png)

Depuis le poste Windows, on se connecte avec `ssh oumou@192.168.1.53`, ce qui veut dire « se connecter à la machine 192.168.1.53 avec le compte oumou ». Une fois connecté, le message d’accueil d’Ubuntu s’affiche et l’invite devient oumou@oumou-VirtualBox : on est maintenant sur le serveur, et les commandes tapées s’exécutent sur lui et non sur Windows.

![](images/ssh/04-connexion-client-ssh.png)

## 3. Configuration des clés SSH :

Au lieu du mot de passe, on peut se connecter avec une paire de clés, ce qui est plus sûr. Une paire est faite de deux fichiers : une clé privée, qui reste secrète sur la machine, et une clé publique, qu’on peut donner aux autres machines. On les génère sur le serveur avec `ssh-keygen -t rsa`. Une paire existait déjà : on a accepté de la remplacer. Les deux fichiers créés sont `id_rsa` (clé privée) et `id_rsa.pub` (clé publique).

![](images/ssh/05-generation-cles.png)

La commande `ls -a` liste tous les fichiers, y compris les fichiers cachés, dont le nom commence par un point. On y voit le dossier `.ssh` (surligné), où SSH range les clés.

![](images/ssh/06-dossier-ssh-cache.png)

On entre dans ce dossier avec `cd .ssh` puis on affiche son contenu avec `ls` : on retrouve `id_rsa` et `id_rsa.pub`. Le fichier `authorized_keys` contient la liste des clés publiques autorisées à se connecter à la machine.

![](images/ssh/07-contenu-cles-ssh.png)

Ensuite, on envoie la clé vers l’autre machine avec `scp`, la commande qui copie des fichiers à travers SSH : `scp id_rsa oumou@192.168.1.53:/home/oumou`. Elle copie le fichier `id_rsa` dans le dossier `/home/oumou` de la machine 192.168.1.53.

![](images/ssh/08-copie-cle-scp.png)

## 4. Tunnel SSH en ligne de commande :

Un tunnel SSH permet d’envoyer les données d’un autre service, ici le web (HTTP), à l’intérieur d’une connexion SSH. Depuis Windows, on crée le tunnel avec `ssh -L 1024:127.0.0.1:80 oumou@192.168.1.53`. Dans cette commande, l’option `-L` veut dire que tout ce qui est envoyé au port 1024 de notre machine est transmis, par SSH, au port 80 du serveur, qui est le port du serveur web. L’adresse `127.0.0.1` désigne le serveur lui-même, vu depuis le serveur.

![](images/ssh/09-tunnel-ssh.png)

La session s’ouvre et l’invite du serveur apparaît.

Un serveur web est installé sur le serveur Ubuntu. Dans un navigateur du client, on ouvre `http://localhost:1024`. La page s’affiche : la demande est passée par le tunnel, donc il fonctionne.

![](images/ssh/10-page-web-tunnel.png)

## Conclusion

Ce TP nous a permis de comprendre comment SSH sécurise l’accès à une machine distante. On a vérifié que le serveur SSH fonctionnait sur Ubuntu, puis on s’est connectés depuis un poste Windows avec la commande `ssh`. Tout ce qu’on échange avec le serveur est chiffré.

On a aussi généré une paire de clés SSH et on l’a copiée d’une machine à l’autre avec `scp`. Se connecter avec des clés est plus sûr qu’avec un simple mot de passe. Enfin, on a créé un tunnel SSH avec l’option `-L` et on a pu afficher la page du serveur web depuis le navigateur du client, en passant par le port 1024.

Au final, SSH est simple à utiliser et très pratique pour accéder à un serveur à distance en toute sécurité.