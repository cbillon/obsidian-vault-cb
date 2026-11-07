---
link: https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/
byline: Nadia Dubois
site: Tech Insider
date: 2026-11-02T11:51
excerpt: "UFW sur Ubuntu 26.04 LTS et 26.10 : configurez votre pare-feu Ubuntu
  en 13 étapes et 45 minutes, avec script, Docker et dépannage."
slurped: 2026-11-03T17:45
title: "UFW : Pare-feu Ubuntu en 13 Étapes, 45 Min [2026]"
---

2 November 2026

23 min de lecture

Un serveur Ubuntu fraîchement installé n’a aucun pare-feu actif. Le paquet existe, la commande aussi, mais UFW reste désactivé tant que vous ne l’allumez pas vous-même. Ce guide du 02 novembre 2026 explique comment configurer UFW, le pare-feu Ubuntu par défaut, en 13 étapes et environ 45 minutes, avec un script final réutilisable.

1. [UFW sur Ubuntu en novembre 2026 : l’état des lieux](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-0)
2. [Prérequis et versions à vérifier avant de commencer](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-1)
3. [Phase 1 : préparer le terrain (étapes 1 à 3)](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-2)

1. [Étape 1 : vérifier la version d’Ubuntu et d’UFW](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-3)
2. [Étape 2 : inventorier les ports réellement ouverts](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-4)
3. [Étape 3 : poser un filet de sécurité avant toute modification](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-5)

5. [Phase 2 : verrouiller l’accès SSH sans se couper (étapes 4 et 5)](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-6)

1. [Étape 4 : fixer les politiques par défaut](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-7)
2. [Étape 5 : autoriser SSH, puis activer UFW](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-8)

7. [Phase 3 : ouvrir les services utiles (étapes 6 à 8)](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-9)

1. [Étape 6 : ouvrir HTTP et HTTPS avec les profils d’application](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-10)
2. [Étape 7 : restreindre SSH à votre adresse ou à votre sous-réseau](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-11)
3. [Étape 8 : freiner les tentatives de force brute avec ufw limit](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-12)

9. [Phase 4 : IPv6 et journalisation (étapes 9 et 10)](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-13)

1. [Étape 9 : contrôler que IPv6 est bien filtré](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-14)
2. [Étape 10 : activer et lire les journaux](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-15)

11. [Phase 5 : gérer, tester et sauvegarder les règles (étape 11)](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-16)

1. [Étape 11 : tester de l’extérieur et maintenir la table](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-17)

13. [Phase 6 : Docker, Kubernetes et trafic routé (étape 12)](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-18)

1. [Étape 12 : comprendre pourquoi Docker contourne UFW](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-19)

15. [Projet complet : un script UFW réutilisable (étape 13)](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-20)

1. [Étape 13 : automatiser la base de référence](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-21)

17. [Les 8 erreurs courantes qui piègent les administrateurs](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-22)
18. [Dépannage : 12 problèmes UFW et leurs solutions](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-23)

1. [Cas 1 : vous êtes enfermé dehors](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-24)
2. [Cas 2 : le pare-feu s’éteint après un redémarrage](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-25)
3. [Cas 3 : les règles ne correspondent pas à ce que vous voyez dans nmap](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-26)

20. [Astuces avancées pour un pare-feu Ubuntu plus fin](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-27)

1. [Créer un profil d’application maison](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-28)
2. [Lier une règle à une interface](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-29)
3. [Simuler avant d’appliquer et automatiser](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-30)

22. [UFW, nftables, CrowdSec, OPNsense : quel outil pour quel besoin](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-31)
23. [FAQ : vos questions sur UFW et le pare-feu Ubuntu](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-32)

1. [UFW est-il activé par défaut sur Ubuntu 26.04 et 26.10 ?](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-33)
2. [Quelle version d’UFW trouve-t-on sur ces deux versions d’Ubuntu ?](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-34)
3. [Faut-il choisir Ubuntu 26.04 LTS ou 26.10 pour un serveur ?](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-35)
4. [UFW protège-t-il les ports publiés par Docker ?](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-36)
5. [Comment réinitialiser UFW et repartir de zéro ?](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-37)
6. [UFW remplace-t-il iptables ou nftables ?](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-38)
7. [Mon hébergeur fournit déjà un pare-feu, UFW reste-t-il utile ?](https://tech-insider.org/fr/ufw-pare-feu-ubuntu-26-04-26-10-2026/#toc-39)

Le calendrier a bougé ces derniers mois. Ubuntu 26.04 LTS, nom de code Resolute Raccoon, est sorti le 23 avril 2026, puis la première mise à jour ponctuelle 26.04.1 est arrivée le 27 août. Ubuntu 26.10 Stonking Stingray a suivi le 15 octobre 2026, comme le [résume la presse spécialisée](https://letsdatascience.com/news/canonical-releases-ubuntu-2610-with-local-speech-to-text-and-12f160a3). Bonne nouvelle : aucune source officielle consultée n’annonce de renommage, de retrait ni d’abandon d’UFW sur ces deux versions.

Google · Sources préférées

Ne manquez aucune actu tech sur Google

Ajoutez Tech Insider une seule fois dans l'app Google pour retrouver nos articles dans vos suggestions.

[Ajouter](https://www.google.com/preferences/source?hl=fr&q=https%3A%2F%2Ftech-insider.org%2Ffr%2F)

## UFW sur Ubuntu en novembre 2026 : l’état des lieux

UFW signifie Uncomplicated Firewall. La documentation Ubuntu le présente comme une interface simplifiée au-dessus d’iptables et de netfilter, capable de gérer un pare-feu hôte en IPv4 comme en IPv6. Si vous voulez comprendre la couche située dessous, notre guide sur [nftables comme pare-feu Linux](https://tech-insider.org/fr/nftables-pare-feu-linux-2026/) détaille le moteur que UFW pilote en coulisses.

Les paquets Ubuntu embarquent la branche amont 0.36.2. D’après la page de développement UFW d’Ubuntu, Ubuntu 26.04 LTS livre la version de paquet 0.36.2-9build1 et Ubuntu 26.10 livre la 0.36.2-10. La procédure ci-dessous s’applique donc aux deux versions, sous réserve de vérifier les commandes dans la documentation propre à chacune.

|Version Ubuntu|Nom de code|Sortie|Paquet ufw|Statut au 02/11/2026|
|---|---|---|---|---|
|26.04 LTS|Resolute Raccoon|23 avril 2026|0.36.2-9build1|LTS, choix recommandé pour la production|
|26.04.1 LTS|Resolute Raccoon|Non communiqué|Base 26.04|Première mise à jour ponctuelle|
|26.10|Stonking Stingray|15 octobre 2026|0.36.2-10|Intermédiaire, support jusqu’en juillet 2027|
|27.04|Tenacious T-Rex|Non publiée|Sans objet|En développement, aucune date finale confirmée ici|

Pour un serveur qui doit tenir plusieurs années, choisissez la 26.04 LTS. La 26.10 ne reçoit que neuf mois de maintenance, ce qui la réserve aux machines de test ou aux postes qui ont besoin de composants récents. Pour le reste, le pare-feu Ubuntu se pilote avec les mêmes commandes UFW sur les deux versions.

Gardez aussi en tête la portée de l’outil. Le manuel d’UFW précise que son interface en ligne de commande ne vise pas à couvrir toutes les fonctions d’un pare-feu, mais à ajouter ou retirer simplement des règles courantes. C’est exactement ce qu’on lui demande sur un serveur web, un serveur de fichiers ou une machine de rebond SSH. Pour des topologies de routage complexes, regardez plutôt la section sur les alternatives en fin d’article.

## Prérequis et versions à vérifier avant de commencer

Le matériel compte peu. Une machine virtuelle à 1 vCPU suffit, car UFW ne consomme presque rien au repos. Ce qui compte, c’est l’accès de secours. Si vous configurez un pare-feu sur un serveur distant, vous devez pouvoir en reprendre la main sans SSH, via la console de votre hébergeur (OVHcloud, Scaleway, Hetzner, Infomaniak ou autre).

|Élément|Version ou condition|Pourquoi|
|---|---|---|
|Système|Ubuntu Server 26.04 LTS (recommandé) ou 26.10|Paquet ufw 0.36.2 sur les deux|
|Compte|Utilisateur avec sudo|Toutes les commandes UFW exigent les droits root|
|Accès|Une session SSH ouverte et une console de secours|Éviter de se couper de la machine|
|Réseau|Votre IP publique fixe, ou un VPN|Restreindre SSH à une source connue|
|Outils de test|nmap et ss sur un second poste|Vérifier de l’extérieur ce que le pare-feu laisse passer|
|Optionnel|Docker installé|Étape 12 sur le contournement du pare-feu|

Docker n’est utile qu’à l’étape 12. Si vous ne l’avez pas encore, suivez d’abord notre tutoriel pour [installer Docker sur Ubuntu](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/), dont les commandes d’installation restent valables sur les versions plus récentes. Le reste du guide fonctionne sans conteneur.

Prévoyez aussi ces trois informations avant de taper la moindre règle : l’adresse IP depuis laquelle vous administrez le serveur, le port SSH réellement utilisé (22 par défaut) et la liste des services qui doivent rester joignables depuis Internet. Notez-les dans un fichier texte. Vous en aurez besoin à presque chaque étape.

## Phase 1 : préparer le terrain (étapes 1 à 3)

### Étape 1 : vérifier la version d’Ubuntu et d’UFW

Commencez par confirmer ce que vous administrez. Une erreur de machine est la première cause d’incident sur les pare-feu, surtout quand on jongle avec plusieurs onglets de terminal.

```
lsb_release -ds
ufw version
apt policy ufw
sudo ufw status
```

Sur une 26.04 LTS standard, la sortie ressemble à ceci. Le numéro de paquet exact peut évoluer avec les mises à jour de sécurité.

```
Ubuntu 26.04 LTS
ufw 0.36.2
ufw:
  Installed: 0.36.2-9build1
  Candidate: 0.36.2-9build1
Status: inactive
```

Le dernier mot compte : **inactive**. Votre serveur est actuellement ouvert à tout service qui écoute sur une interface publique. Si la commande répond que ufw est introuvable, installez le paquet avec `sudo apt update && sudo apt install ufw`.

### Étape 2 : inventorier les ports réellement ouverts

Avant de filtrer, regardez ce qui écoute. Un pare-feu bien réglé ne remplace jamais le nettoyage des services inutiles. La commande `ss` liste les sockets en écoute avec le processus associé.

```
sudo ss -tulpn
```

```
Netid State  Recv-Q Send-Q Local Address:Port  Peer Address:Port Process
tcp   LISTEN 0      4096         0.0.0.0:22         0.0.0.0:*     users:(("sshd",pid=812,fd=3))
tcp   LISTEN 0      511          0.0.0.0:80         0.0.0.0:*     users:(("nginx",pid=1204,fd=6))
tcp   LISTEN 0      4096       127.0.0.1:5432       0.0.0.0:*     users:(("postgres",pid=990,fd=5))
udp   UNCONN 0      0          127.0.0.54:53        0.0.0.0:*     users:(("systemd-resolve",pid=601,fd=15))
```

Lisez la colonne Local Address. Une adresse en `0.0.0.0` ou `[::]` écoute sur toutes les interfaces et sera exposée. Une adresse en `127.0.0.1`, comme PostgreSQL ici, reste locale et n’a pas besoin de règle. Dans cet exemple, seuls SSH et nginx doivent être ouverts.

### Étape 3 : poser un filet de sécurité avant toute modification

Voici le réflexe qui sauve des week-ends. Planifiez la désactivation automatique du pare-feu dans cinq minutes. Si vous vous enfermez dehors, UFW s’éteindra tout seul et SSH redeviendra accessible. Une fois que tout fonctionne, vous annulez le minuteur.

```
sudo systemd-run --on-active=300 --unit=ufw-rollback /usr/sbin/ufw disable
systemctl list-timers ufw-rollback.timer
```

Sauvegardez aussi la configuration existante. Le dossier `/etc/ufw` contient les fichiers de règles et les paramètres généraux. Une copie horodatée permet un retour arrière précis.

```
sudo cp -a /etc/ufw /root/ufw-backup-$(date +%Y%m%d-%H%M)
sudo ls /root | grep ufw-backup
```

Ouvrez enfin une seconde session SSH que vous laisserez intacte pendant toute la manipulation. Une connexion déjà établie survit à l’activation du pare-feu, car UFW suit les connexions en cours. Cette session de secours sert de témoin.

## Phase 2 : verrouiller l’accès SSH sans se couper (étapes 4 et 5)

### Étape 4 : fixer les politiques par défaut

La philosophie d’un pare-feu serveur tient en une phrase : tout refuser en entrée, tout autoriser en sortie, puis percer des trous précis. La configuration de base d’UFW applique ce modèle et suit les connexions établies pour laisser passer les réponses légitimes.

```
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

```
Default incoming policy changed to 'deny'
(be sure to update your rules accordingly)
Default outgoing policy changed to 'allow'
(be sure to update your rules accordingly)
```

À ce stade, rien n’est encore appliqué, puisque le pare-feu reste inactif. Les politiques sont simplement enregistrées. Ne passez pas la sortie en refus par défaut sur un premier essai. Vous bloqueriez DNS, les dépôts apt et les mises à jour de sécurité, ce qui transforme un serveur sain en machine qui ne se patche plus.

### Étape 5 : autoriser SSH, puis activer UFW

L’ordre est non négociable. Ajoutez la règle SSH avant d’activer, jamais après. La documentation Ubuntu montre le même enchaînement, et la documentation Kubernetes de Canonical sur UFW commence elle aussi par autoriser SSH, comme le détaille la [page officielle de configuration d’UFW pour Canonical Kubernetes](https://documentation.ubuntu.com/canonical-kubernetes/release-1.35/snap/howto/networking/ufw/).

```
sudo ufw allow 22/tcp comment 'SSH admin'
sudo ufw enable
sudo ufw status verbose
```

UFW prévient que l’activation peut couper les connexions SSH existantes et demande confirmation. Répondez `y`. Votre session de secours doit rester vivante. Voici la sortie attendue.

```
Command may disrupt existing ssh connections. Proceed with operation (y|n)? y
Firewall is active and enabled on system startup
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    Anywhere                   # SSH admin
22/tcp (v6)                ALLOW IN    Anywhere (v6)              # SSH admin
```

Testez immédiatement depuis un troisième terminal : ouvrez une nouvelle connexion SSH. Si elle réussit, vous pouvez annuler le minuteur de secours avec `sudo systemctl stop ufw-rollback.timer`. Sinon, patientez cinq minutes, le pare-feu se coupera et vous reprendrez la main.

## Phase 3 : ouvrir les services utiles (étapes 6 à 8)

### Étape 6 : ouvrir HTTP et HTTPS avec les profils d’application

Deux méthodes coexistent pour ouvrir un service. La première cite le port et le protocole. La seconde s’appuie sur les profils d’application que les paquets déposent dans `/etc/ufw/applications.d/`. Les profils évitent les erreurs de frappe et suivent les changements de ports d’un paquet à l’autre.

```
sudo ufw app list
sudo ufw app info 'Nginx Full'
```

```
Available applications:
  Nginx Full
  Nginx HTTP
  Nginx HTTPS
  OpenSSH

Profile: Nginx Full
Title: Web Server (Nginx, HTTP + HTTPS)
Description: Small, but very powerful and efficient web server

Ports:
  80,443/tcp
```

Les profils n’apparaissent qu’après l’installation du paquet concerné. Si vous n’avez pas nginx, la liste ne montrera que OpenSSH. Pour ouvrir le web, voici les deux écritures équivalentes. Choisissez l’une, pas les deux, sinon vous créerez des doublons dans la table.

```
sudo ufw allow 'Nginx Full'
sudo ufw allow 80,443/tcp comment 'Web public'
```

La seconde ligne montre un détail utile : on peut regrouper plusieurs ports d’un même protocole en les séparant par une virgule. Pour une plage, utilisez la notation `6000:6010/tcp`. Le protocole est obligatoire dès qu’on cite plusieurs ports ou une plage.

### Étape 7 : restreindre SSH à votre adresse ou à votre sous-réseau

Un SSH ouvert au monde entier reçoit des tentatives de connexion en continu. Si vous avez une IP fixe ou un VPN, réduisez la surface d’exposition. UFW évalue les règles dans l’ordre et s’arrête à la première qui correspond. Il faut donc ajouter la règle restreinte puis supprimer la règle large. Dans l’exemple, remplacez l’adresse indiquée par la vôtre.

```
sudo ufw allow from 203.0.113.10 to any port 22 proto tcp comment 'SSH depuis le bureau'
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp comment 'SSH depuis le LAN'
sudo ufw status numbered
```

```
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 22/tcp                     ALLOW IN    Anywhere                   # SSH admin
[ 2] 80,443/tcp                 ALLOW IN    Anywhere                   # Web public
[ 3] 22/tcp                     ALLOW IN    203.0.113.10               # SSH depuis le bureau
[ 4] 22/tcp                     ALLOW IN    192.168.1.0/24             # SSH depuis le LAN
[ 5] 22/tcp (v6)                ALLOW IN    Anywhere (v6)              # SSH admin
[ 6] 80,443/tcp (v6)            ALLOW IN    Anywhere (v6)              # Web public
```

Tant que la règle 1 existe, SSH reste ouvert à tous, quelles que soient les règles 3 et 4. Testez d’abord une connexion depuis l’IP autorisée. Ensuite seulement, supprimez les règles larges, en commençant par le numéro le plus élevé pour ne pas décaler la numérotation.

```
sudo ufw delete 5
sudo ufw delete 1
sudo ufw status numbered
```

Attention si votre adresse change (abonnement grand public, réseau mobile). Une règle trop stricte vous enferme dehors. Dans ce cas, passez par un VPN à adresse stable, ou gardez la limitation de débit de l’étape suivante plutôt qu’une liste blanche.

### Étape 8 : freiner les tentatives de force brute avec ufw limit

Quand SSH doit rester joignable depuis n’importe où, la commande `limit` offre une défense de base. Elle autorise le trafic, mais refuse les connexions d’une adresse qui en tente trop sur une courte période. Les seuils exacts figurent dans la page de manuel `ufw(8)`, relisez-les avant de vous reposer dessus.

```
sudo ufw limit 22/tcp comment 'SSH avec limitation'
sudo ufw status | grep 22
```

```
22/tcp                     LIMIT       Anywhere                   # SSH avec limitation
22/tcp (v6)                LIMIT       Anywhere (v6)              # SSH avec limitation
```

Ne cumulez pas `allow` et `limit` sur le même port. Si vous avez déjà une règle `allow 22/tcp`, supprimez-la avant d’ajouter la limite, sinon la première règle gagne et la limitation ne sert à rien. Cette protection ralentit les robots paresseux, mais elle ne remplace ni les clés SSH ni la désactivation des mots de passe.

|Commande|Effet|Quand l’utiliser|
|---|---|---|
|ufw allow 443/tcp|Ouvre un port à tous|Service public (web, API)|
|ufw allow from IP to any port 22|Ouvre un port à une source précise|Administration depuis une IP fixe|
|ufw limit 22/tcp|Autorise avec limitation des tentatives|SSH exposé à Internet|
|ufw deny from IP|Bloque une source|Écarter une adresse abusive|
|ufw route allow …|Autorise le trafic routé|Passerelle, conteneurs, VPN|
|ufw delete N|Supprime la règle numéro N|Ménage après un test|

## Phase 4 : IPv6 et journalisation (étapes 9 et 10)

### Étape 9 : contrôler que IPv6 est bien filtré

Le piège classique : filtrer parfaitement l’IPv4 et laisser l’IPv6 grand ouvert. UFW gère les deux familles, et vous avez déjà vu les lignes marquées `(v6)` dans les sorties précédentes. Elles apparaissent parce que le paramètre IPv6 est actif dans le fichier de configuration par défaut. Vérifiez-le plutôt que de le supposer.

```
grep -E '^IPV6' /etc/default/ufw
ip -6 addr show scope global | grep inet6
```

```
IPV6=yes
    inet6 2001:db8:1234:5678::2/64 scope global
```

Si la valeur affiche `no`, corrigez-la dans `/etc/default/ufw` puis rechargez avec `sudo ufw disable && sudo ufw enable`. Les règles déjà créées ne se dupliquent pas rétroactivement en IPv6 sans ce cycle. Pour une règle propre à une famille, donnez une adresse explicite, par exemple `sudo ufw allow from 2001:db8::/32 to any port 22 proto tcp`.

### Étape 10 : activer et lire les journaux

Un pare-feu muet est un pare-feu inutile en cas d’incident. UFW écrit ses événements dans `/var/log/ufw.log` via le journal du noyau. Les niveaux disponibles sont `off`, `low`, `medium`, `high` et `full`. Le niveau `low`, déjà actif après l’étape 5, suffit pour commencer. Montez à `medium` quand vous investiguez, puis redescendez, car les journaux grossissent vite sur un serveur exposé.

```
sudo ufw logging medium
sudo tail -n 5 /var/log/ufw.log
sudo grep 'UFW BLOCK' /var/log/ufw.log | awk '{print $12}' | sort | uniq -c | sort -rn | head
```

```
Nov  2 11:42:07 srv01 kernel: [ 3529.289825] [UFW BLOCK] IN=eth0 OUT= MAC=00:11:22:33:44:55:66:77:88:99:aa:bb:cc:dd SRC=198.51.100.23 DST=203.0.113.50 LEN=60 TOS=0x00 PREC=0x00 TTL=52 ID=0 DF PROTO=TCP SPT=44312 DPT=3389 WINDOW=64240 SYN
     14 SRC=198.51.100.23
      6 SRC=198.51.100.77
```

Une ligne `[UFW BLOCK]` contient l’interface (IN), l’adresse source (SRC), la destination (DST), le protocole (PROTO) et le port visé (DPT). Ici, une adresse sonde le port 3389, celui du bureau à distance Windows, que votre serveur Ubuntu n’expose de toute façon pas. Ces lignes alimentent aussi d’autres outils. Notre guide sur [CrowdSec en pare-feu collaboratif](https://tech-insider.org/fr/crowdsec-pare-feu-collaboratif-waf-2026/) montre comment transformer ces blocages en décisions partagées.

Pensez à la rotation. Ubuntu fournit une configuration logrotate pour `ufw.log`, mais vérifiez que la rétention colle à vos obligations. En France, une durée de conservation des journaux de connexion se règle avec votre DPO ou votre RSSI, pas au hasard.

## Phase 5 : gérer, tester et sauvegarder les règles (étape 11)

### Étape 11 : tester de l’extérieur et maintenir la table

Une règle n’est validée que si vous la testez depuis une autre machine. Lancez un scan nmap ciblé vers l’IP publique du serveur depuis un poste qui ne figure pas dans vos listes blanches. Vous devez voir uniquement les ports que vous avez décidé d’ouvrir.

```
nmap -Pn -p 22,80,443,3306,5432 203.0.113.50
```

```
PORT     STATE    SERVICE
22/tcp   filtered ssh
80/tcp   open     http
443/tcp  open     https
3306/tcp filtered mysql
5432/tcp filtered postgresql
```

Le statut `filtered` indique que les paquets sont éliminés sans réponse, ce qui correspond à la politique de refus d’UFW. Ici, SSH apparaît filtré depuis cette machine parce que la règle restreinte à l’étape 7 ne l’autorise pas. C’est le comportement voulu.

Côté maintenance, trois commandes suffisent au quotidien. `ufw show added` affiche les règles telles que vous les avez saisies, ce qui permet de les rejouer. `ufw insert 1 deny from IP` place une règle en tête quand l’ordre compte. `ufw reload` recharge la configuration sans couper le pare-feu. Un point d’attention sur ce dernier : un rapport de bogue publié sur Launchpad en octobre 2026 décrit un cas où un rechargement qui échoue écrit `ENABLED=no` dans `ufw.conf`. Selon ce [signalement Launchpad (bogue 2170467)](https://bugs.launchpad.net/ufw/+bug/2170467), le pare-feu peut alors rester désactivé après un redémarrage. Le correctif n’est pas confirmé à ce jour, donc vérifiez l’état après chaque rechargement.

```
sudo ufw reload
sudo ufw status | head -n 1
grep ENABLED /etc/ufw/ufw.conf
```

Si la dernière commande renvoie `ENABLED=no` alors que vous attendiez un pare-feu actif, remettez la valeur à `yes` et relancez `sudo ufw enable`. Ajoutez ce contrôle à votre supervision, nous y revenons dans le script final.

## Phase 6 : Docker, Kubernetes et trafic routé (étape 12)

### Étape 12 : comprendre pourquoi Docker contourne UFW

C’est la surprise la plus coûteuse de ce tutoriel. Vous lancez un conteneur avec `-p 8080:80`, UFW affiche un refus par défaut en entrée, et pourtant le port 8080 répond depuis Internet. La cause tient à l’architecture. Docker écrit lui-même ses règles de traduction d’adresses et de transfert dans netfilter, et ces règles passent avant celles qu’UFW gère pour le trafic entrant vers la machine. Les paquets destinés à un conteneur suivent le chemin du routage, pas celui du trafic local que vos règles `ufw allow` contrôlent.

Les sources consultées pour cet article ne documentent pas de changement de ce comportement sur Ubuntu 26.04 ou 26.10, donc partez du principe qu’il subsiste et testez-le vous-même. La vérification prend deux minutes.

```
docker run -d --name test-ufw -p 8080:80 nginx:stable
sudo ufw status | grep 8080
nmap -Pn -p 8080 203.0.113.50
```

```
(aucune ligne ufw pour 8080)
PORT     STATE SERVICE
8080/tcp open  http-alt
```

Aucune règle UFW, et pourtant le port est ouvert. Trois stratégies s’offrent à vous, de la plus simple à la plus fine.

1. **Publier sur l’interface locale.** Écrivez `-p 127.0.0.1:8080:80`. Le port reste invisible depuis l’extérieur, et un reverse proxy local (nginx, Caddy, Traefik) sert le public sur 80 et 443, que vous contrôlez avec UFW.
2. **Utiliser la chaîne DOCKER-USER.** Docker réserve cette chaîne aux règles de l’administrateur, évaluées avant les siennes. Vous y filtrez le trafic routé vers les conteneurs.
3. **Passer par un outil de pont comme ufw-docker.** Ce projet communautaire adapte les fichiers d’UFW pour que les règles `ufw route allow` s’appliquent aux conteneurs. Lisez son code avant de l’installer sur un serveur de production.

Pour la deuxième stratégie, voici une règle qui n’autorise le port 8080 qu’à une adresse. Elle utilise le suivi de connexion, car la chaîne DOCKER-USER voit l’adresse déjà traduite. Elle n’est pas persistante, donc intégrez-la ensuite à votre script de démarrage ou à `/etc/ufw/after.rules`.

```
sudo iptables -I DOCKER-USER -i eth0 -p tcp -m conntrack --ctorigdstport 8080 --ctdir ORIGINAL ! -s 203.0.113.10 -j DROP
sudo iptables -L DOCKER-USER -n --line-numbers
```

Remplacez `eth0` par l’interface publique réelle, visible avec `ip -br link`. Après la règle, relancez le scan nmap : le port doit passer en `filtered` depuis toute autre adresse. Si votre pile utilise aussi des réseaux internes entre conteneurs, ne bloquez que l’interface publique pour ne pas casser les échanges internes.

Le même raisonnement vaut pour Kubernetes et les machines qui font passer du trafic entre interfaces. Pour le transfert, UFW distingue le trafic routé du trafic local. Voyez la politique routée et le paramètre de transfert dans `/etc/default/ufw`.

```
grep -E 'FORWARD' /etc/default/ufw
sudo ufw default allow routed
sudo ufw route allow in on eth0 out on eth1 to 10.0.0.0/8 from 192.168.0.0/16
```

La dernière ligne reprend la syntaxe du manuel d’UFW pour une règle de routage entre deux interfaces. Elle autorise le trafic entré par la première interface et sorti par la seconde, entre les deux plages indiquées. Adaptez les interfaces et les plages à votre topologie, et limitez toujours la règle à ce dont le cluster a besoin.

## Projet complet : un script UFW réutilisable (étape 13)

### Étape 13 : automatiser la base de référence

Tout ce que vous avez fait à la main tient dans un script. Il sauvegarde la configuration, arme le minuteur de secours, applique les politiques, ouvre SSH selon deux modes (liste blanche ou limitation), ouvre le web si besoin, puis active le pare-feu. Enregistrez-le sous `/usr/local/sbin/ufw-baseline.sh`.

```
#!/usr/bin/env bash
set -eu

ADMIN_IP="${ADMIN_IP:-}"
SSH_PORT="${SSH_PORT:-22}"
WEB="${WEB:-yes}"
ROLLBACK_SECONDS="${ROLLBACK_SECONDS:-300}"

if [ "$(id -u)" -ne 0 ]
then
  echo "Lancez ce script avec sudo" >&2
  exit 1
fi

if ! command -v ufw >/dev/null
then
  apt-get update -qq
  apt-get install -y ufw
fi

cp -a /etc/ufw "/root/ufw-backup-$(date +%Y%m%d-%H%M%S)"

systemctl stop ufw-rollback.timer 2>/dev/null || true
systemd-run --on-active="$ROLLBACK_SECONDS" --unit=ufw-rollback /usr/sbin/ufw disable >/dev/null
echo "Filet de sécurité armé pour ${ROLLBACK_SECONDS} secondes"

ufw default deny incoming
ufw default allow outgoing

if [ -n "$ADMIN_IP" ]
then
  ufw allow from "$ADMIN_IP" to any port "$SSH_PORT" proto tcp comment 'SSH admin'
else
  ufw limit "${SSH_PORT}/tcp" comment 'SSH avec limitation'
fi

if [ "$WEB" = "yes" ]
then
  ufw allow 80,443/tcp comment 'Web public'
fi

ufw logging low
ufw --force enable
ufw status verbose

echo "Ouvrez une nouvelle session SSH pour tester, puis exécutez : systemctl stop ufw-rollback.timer"
```

Le script est rejouable. Les règles identiques ne se dupliquent pas, car UFW signale qu’elles existent déjà. Lancez-le avec vos paramètres.

```
sudo chmod 750 /usr/local/sbin/ufw-baseline.sh
sudo ADMIN_IP=203.0.113.10 SSH_PORT=22 WEB=yes /usr/local/sbin/ufw-baseline.sh
```

```
Filet de sécurité armé pour 300 secondes
Default incoming policy changed to 'deny'
Default outgoing policy changed to 'allow'
Rules updated
Rules updated (v6)
Rules updated
Rules updated (v6)
Logging enabled
Firewall is active and enabled on system startup
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    203.0.113.10               # SSH admin
80,443/tcp                 ALLOW IN    Anywhere                   # Web public
80,443/tcp (v6)            ALLOW IN    Anywhere (v6)              # Web public
```

Ajoutez maintenant un contrôle de santé. Il répond au bogue de rechargement évoqué plus haut et à toute désactivation accidentelle. Placez-le dans `/usr/local/sbin/ufw-check.sh`.

```
#!/usr/bin/env bash
if ! /usr/sbin/ufw status | grep -q '^Status: active'
then
  logger -p auth.crit -t ufw-check "Pare-feu UFW inactif"
  exit 2
fi

if ! grep -q '^ENABLED=yes' /etc/ufw/ufw.conf
then
  logger -p auth.warning -t ufw-check "ENABLED n'est pas à yes dans ufw.conf"
  exit 3
fi

exit 0
```

```
echo '*/15 * * * * root /usr/local/sbin/ufw-check.sh' | sudo tee /etc/cron.d/ufw-check
sudo chmod 755 /usr/local/sbin/ufw-check.sh
sudo /usr/local/sbin/ufw-check.sh && echo 'UFW en bonne santé'
```

Quinze minutes de délai maximum avant une alerte dans le journal système, que votre outil de supervision peut ensuite remonter. Vous disposez désormais d’un pare-feu documenté, testé et surveillé. Le reste de l’article sert à éviter les écueils et à dépanner.

## Les 8 erreurs courantes qui piègent les administrateurs

Ces huit situations reviennent sans cesse dans les tickets d’assistance. Les connaître évite la plupart des mauvaises soirées.

1. **Activer avant d’autoriser SSH.** La commande `ufw enable` sans règle SSH vous éjecte de toute nouvelle connexion. Autorisez toujours d’abord.
2. **Oublier le protocole.** `ufw allow 53` ouvre TCP et UDP, alors que DNS en pratique ne nécessite souvent que l’un des deux. Écrivez `53/udp` ou `53/tcp` pour rester précis.
3. **Ignorer l’ordre des règles.** La première règle qui correspond gagne. Une règle `deny` placée après un `allow` large ne sert à rien. Utilisez `ufw insert`.
4. **Refuser la sortie par défaut sans liste blanche.** Vous coupez DNS, apt, NTP et les certificats. Commencez en autorisant la sortie.
5. **Croire qu’UFW protège les conteneurs.** Voir l’étape 12. Testez avec nmap depuis l’extérieur, jamais seulement avec `ufw status`.
6. **Mélanger UFW et des règles iptables ou nftables manuelles.** Deux outils qui écrivent dans netfilter se marchent dessus. Choisissez un propriétaire des règles.
7. **Doubler le pare-feu de l’hébergeur sans le savoir.** Les groupes de sécurité du cloud filtrent avant votre machine. Un port ouvert dans UFW mais fermé chez l’hébergeur reste injoignable, et l’inverse aussi.
8. **Changer le port SSH sans toucher au service.** Sur les versions récentes d’Ubuntu, SSH peut démarrer via une activation par socket. Modifier seulement la directive Port de `sshd_config` ne suffit alors pas toujours. Vérifiez avec `ss -tlnp` avant de fermer le port 22.

Un neuvième point, plus subtil : la version choisie. Si vous installez la 26.10 en production par curiosité, vous devrez migrer avant juillet 2027, date de fin de sa maintenance. Pour un serveur qui doit durer, restez sur la 26.04 LTS.

## Dépannage : 12 problèmes UFW et leurs solutions

Le tableau ci-dessous couvre les pannes les plus fréquentes. Les trois premières méritent un détail, juste après.

|#|Symptôme|Cause probable|Solution|
|---|---|---|---|
|1|Plus d’accès SSH après activation|Règle SSH absente ou trop restrictive|Console de l’hébergeur, puis `ufw allow 22/tcp` ou attente du minuteur de secours|
|2|UFW inactif après redémarrage|ENABLED=no dans ufw.conf|Remettre yes, relancer `ufw enable`, surveiller avec le script de contrôle|
|3|Port de conteneur ouvert malgré UFW|Docker écrit ses propres règles|Publier sur 127.0.0.1 ou filtrer via DOCKER-USER (étape 12)|
|4|Règle IPv4 présente, pas de ligne v6|IPV6=no dans /etc/default/ufw|Passer à yes, puis désactiver et réactiver UFW|
|5|ufw: command not found|Paquet absent ou PATH sans /usr/sbin|`sudo apt install ufw` ou appel par chemin complet|
|6|ERROR: problem running iptables|Modules noyau indisponibles (conteneur, kernel personnalisé)|Vérifier le noyau et les droits, éviter UFW dans un conteneur non privilégié|
|7|Port ouvert mais service injoignable|Aucun service n’écoute, ou écoute locale seulement|`ss -tulpn`, corriger l’adresse d’écoute du service|
|8|ufw.log vide|Journalisation à off, ou rsyslog arrêté|`ufw logging low`, vérifier `systemctl status rsyslog` et le journal systemd|
|9|Profil introuvable (Could not find profile)|Casse ou nom incorrects, paquet non installé|`ufw app list` puis recopier le nom exact entre apostrophes|
|10|Règles en double|Même service ouvert par port et par profil|`ufw status numbered` puis supprimer la copie|
|11|Mises à jour apt en échec|Sortie bloquée par défaut|`ufw default allow outgoing` ou règles de sortie précises|
|12|Routage ou VPN cassé|Politique routée à deny, transfert IP désactivé|`ufw default allow routed` ou `ufw route allow` ciblé|

### Cas 1 : vous êtes enfermé dehors

Ouvrez la console web ou série de votre hébergeur, connectez-vous en local, puis vérifiez l’état et corrigez la règle. Si le minuteur de l’étape 3 tourne encore, patientez, UFW se désactivera seul. Une fois reconnecté, repartez de la liste numérotée pour comprendre ce qui a bloqué.

```
sudo ufw status numbered
sudo ufw allow from 203.0.113.10 to any port 22 proto tcp
sudo systemctl list-timers ufw-rollback.timer
```

### Cas 2 : le pare-feu s’éteint après un redémarrage

Commencez par lire l’état persistant. Le fichier `ufw.conf` porte la valeur qui décide du démarrage, et le service systemd doit être activé. Le rapport Launchpad déjà cité décrit un chemin où un rechargement raté écrit une valeur désactivée. Que vous soyez touché ou non, le contrôle ne coûte rien.

```
grep ENABLED /etc/ufw/ufw.conf
systemctl is-enabled ufw
systemctl is-active ufw
sudo sed -i 's/^ENABLED=no/ENABLED=yes/' /etc/ufw/ufw.conf
sudo ufw enable
```

### Cas 3 : les règles ne correspondent pas à ce que vous voyez dans nmap

Quand l’état d’UFW et le résultat d’un scan divergent, cherchez une autre couche de filtrage. Listez les règles réelles du noyau, vérifiez les groupes de sécurité de l’hébergeur et regardez si un conteneur publie le port. La sortie d’`iptables -S` ou de `nft list ruleset` montre les chaînes d’UFW préfixées par `ufw-`.

```
sudo iptables -S | grep -c ufw
sudo nft list ruleset | head -n 30
sudo iptables -t nat -L DOCKER -n
```

## Astuces avancées pour un pare-feu Ubuntu plus fin

Une fois la base en place, quelques réglages font passer UFW d’un pare-feu correct à un pare-feu bien tenu.

### Créer un profil d’application maison

Pour une API interne qui écoute sur un port dédié, un profil nommé vaut mieux qu’un numéro de port perdu dans l’historique. Créez un fichier dans `/etc/ufw/applications.d/`, puis déclarez-le à UFW.

```
sudo tee /etc/ufw/applications.d/monapi >/dev/null <<'EOF'
[MonAPI]
title=API interne
description=API HTTPS de l'application métier
ports=8443/tcp
EOF
sudo ufw app update MonAPI
sudo ufw allow from 192.168.1.0/24 to any app MonAPI
```

### Lier une règle à une interface

Le manuel d’UFW montre la syntaxe `in on eth0`. Elle sert à réserver un service à une interface, typiquement un VPN. Avec WireGuard, vous pouvez fermer SSH sur Internet et ne l’ouvrir que sur l’interface du tunnel.

```
sudo ufw allow in on wg0 to any port 22 proto tcp comment 'SSH via VPN'
sudo ufw delete limit 22/tcp
sudo ufw status numbered
```

Gardez toutefois une porte de secours, comme la console de l’hébergeur, avant de retirer l’accès public. Un tunnel VPN en panne vous coupe autant qu’une règle erronée.

### Simuler avant d’appliquer et automatiser

L’option `--dry-run` affiche ce qu’UFW ferait sans toucher au pare-feu. Elle aide à relire une règle complexe avant de l’envoyer en production. Pour une flotte de serveurs, rangez votre base dans Ansible, qui propose un module dédié à UFW, afin que chaque machine reçoive la même politique et que les écarts deviennent visibles dans votre dépôt.

```
sudo ufw --dry-run allow 5432/tcp
sudo ufw show added
sudo ufw show listening
```

La commande `ufw show listening` croise les ports en écoute avec les règles en place. C’est un excellent audit mensuel : tout port en écoute sans règle explicite apparaît tout de suite. Ajoutez enfin la désactivation du ping si votre politique l’exige, en modifiant les règles ICMP de `/etc/ufw/before.rules`, puis rechargez et testez de l’extérieur.

## UFW, nftables, CrowdSec, OPNsense : quel outil pour quel besoin

UFW n’est pas la réponse à tout. Il excelle sur un hôte unique, et il atteint ses limites dès que la topologie se complique. Voici comment il se place face aux alternatives que nous avons déjà traitées.

|Outil|Rôle|Point fort|Limite|
|---|---|---|---|
|UFW|Pare-feu hôte simplifié|Syntaxe courte, profils, IPv4 et IPv6 gérés ensemble|Fonctions limitées, Docker le contourne|
|nftables|Moteur de filtrage du noyau|Contrôle fin, jeux de règles lisibles|Courbe d’apprentissage plus raide|
|CrowdSec|Détection et blocage collaboratifs|Réagit aux comportements, s’appuie sur les journaux|Complète le pare-feu, ne le remplace pas|
|OPNsense|Pare-feu et routeur de périmètre|Protège tout un réseau, interface web|Machine ou VM dédiée à prévoir|

Le bon réflexe en production : un pare-feu de périmètre devant le réseau, le pare-feu Ubuntu (UFW) sur chaque hôte pour limiter les mouvements latéraux, et un outil de détection au-dessus. Pour la couche réseau, notre tutoriel pour [installer OPNsense comme pare-feu open source](https://tech-insider.org/fr/installer-opnsense-pare-feu-open-source-2026/) explique comment protéger tout un site. Les deux niveaux ne se font pas concurrence, ils se recoupent exprès. Un attaquant qui franchit l’un se heurte à l’autre.

Côté conformité, un pare-feu hôte documenté et versionné répond à des exigences courantes des référentiels de sécurité. Gardez votre script, vos sorties de `ufw status verbose` et l’historique des changements. Ces traces servent lors d’un audit et lors d’un retour d’expérience après incident.

## FAQ : vos questions sur UFW et le pare-feu Ubuntu

### UFW est-il activé par défaut sur Ubuntu 26.04 et 26.10 ?

Non. Le pare-feu Ubuntu est installé et disponible, mais désactivé tant que vous n’exécutez pas `sudo ufw enable`. Vérifiez avec `sudo ufw status`, qui doit afficher `Status: active` une fois la procédure terminée.

### Quelle version d’UFW trouve-t-on sur ces deux versions d’Ubuntu ?

D’après la page de développement UFW d’Ubuntu, la 26.04 LTS embarque le paquet 0.36.2-9build1 et la 26.10 le paquet 0.36.2-10. Les deux reposent sur la branche amont 0.36.2.

### Faut-il choisir Ubuntu 26.04 LTS ou 26.10 pour un serveur ?

Pour la production, la 26.04 LTS. La 26.10 est une version intermédiaire publiée le 15 octobre 2026, maintenue neuf mois jusqu’en juillet 2027. Elle convient aux tests ou aux besoins de composants récents. Les commandes UFW restent identiques.

### UFW protège-t-il les ports publiés par Docker ?

Pas par défaut. Docker ajoute ses propres règles de transfert, qui passent avant les règles `ufw allow`. Publiez les ports sur 127.0.0.1 derrière un reverse proxy, ou filtrez le trafic routé dans la chaîne DOCKER-USER, puis confirmez avec un scan depuis l’extérieur.

### Comment réinitialiser UFW et repartir de zéro ?

La commande `sudo ufw reset` désactive le pare-feu et supprime toutes les règles, après avoir sauvegardé les anciens fichiers. Sur un serveur distant, elle vous coupe de SSH si vous n’enchaînez pas immédiatement avec votre script de base. Armez d’abord le minuteur de secours.

### UFW remplace-t-il iptables ou nftables ?

Non, il les pilote. UFW est une interface simplifiée qui écrit des règles dans netfilter. Pour des besoins avancés, comme des ensembles d’adresses ou une NAT complexe, un jeu de règles nftables écrit à la main reste plus adapté.

### Mon hébergeur fournit déjà un pare-feu, UFW reste-t-il utile ?

Oui. Le pare-feu de l’hébergeur protège le périmètre, UFW protège la machine elle-même. Si le premier est mal configuré ou contourné, le second limite les dégâts. Gardez les deux cohérents et testez depuis l’extérieur après chaque changement.

## Tendances

1. [Frigos Piratés en France : 50°C, Au Moins Six Enseignes Visées [2026]](https://tech-insider.org/fr/piratage-frigos-france-pourquoi-hackers-supermarches-2026/)
2. [Aircrack-ng : Auditer son Wi-Fi en 13 Étapes [2026]](https://tech-insider.org/fr/aircrack-ng-auditer-wifi-2026/)
3. [Cyber Resilience Act : SBOM en 12 Étapes, 90 Min [2026]](https://tech-insider.org/fr/cyber-resilience-act-sbom-conformite-2026/)
4. [Émulateur Switch 2 : NxEmu en 13 Étapes [2026]](https://tech-insider.org/fr/emulateur-switch-2-nxemu-2026/)
5. [Apple Intelligence en Chine : Qwen dès le 4 nov. [2026]](https://tech-insider.org/fr/apple-intelligence-chine-qwen-alibaba-ios-27-3-2026/)

![Nadia Dubois](https://tech-insider.org/wp-content/uploads/2026/03/ti-author-nadia.jpg)

#### [Nadia Dubois](https://tech-insider.org/fr/author/nadia-dubois/)

AI & Innovation Editor

Nadia Dubois est rédactrice IA & Innovation chez Tech Insider, où elle suit l'évolution rapide de l'intelligence artificielle. Elle a précédemment couvert l'IA et les startups pour La Tribune et contribué à la couverture européenne du MIT Technology Review. Nadia est spécialisée dans l'IA générative, la régulation de l'IA et l'intersection entre technologie et politique industrielle européenne. Elle est diplômée de Sciences Po Paris en linguistique computationnelle et journalisme.

[Voir tous les articles](https://tech-insider.org/fr/author/nadia-dubois/)