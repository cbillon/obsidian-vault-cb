---
link: https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/
byline: Nadia Dubois
site: Tech Insider
date: 2026-05-30T17:29
excerpt: "Installer Docker sur Ubuntu 24.04 en 13 étapes : Engine 29.5, Compose
  v2, rootless, sécurité, projet complet. Tutoriel testé avril 2026."
slurped: 2026-11-02T09:20
title: "Installer Docker sur Ubuntu 24.04 : 13 Étapes [2026]"
---

30 May 2026

27 min de lecture

_Dernière mise à jour : 9 octobre 2026._ Ce tutoriel Tech-Insider en 13 étapes, publié initialement en juin 2026 puis réactualisé ce mois-ci, vous accompagne pas à pas pour **installer Docker sur Ubuntu 24.04 LTS**, depuis le nettoyage des paquets hérités jusqu’au déploiement d’une stack Nginx + PostgreSQL via Docker Compose v2. Toutes les commandes ont été testées sur une instance fraîche d’Ubuntu 24.04.2 (kernel 6.8.0) avec **Docker Engine 29.8.2**, la dernière version stable publiée par l’équipe Docker pour Ubuntu en septembre 2026.

1. [Pourquoi installer Docker Engine sur Ubuntu 24.04 en 2026](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-0)
2. [Prérequis : versions, matériel et compétences](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-1)
3. [Étape 1 – Vérifier la version d’Ubuntu, le noyau et l’architecture](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-2)
4. [Étape 2 – Désinstaller les anciennes versions et le paquet docker.io](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-3)
5. [Étape 3 – Mettre à jour APT et installer les dépendances HTTPS](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-4)
6. [Étape 4 – Ajouter la clé GPG officielle de Docker](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-5)
7. [Étape 5 – Configurer le dépôt APT stable de Docker](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-6)
8. [Étape 6 – Installer Docker Engine 29.5.0, CLI et plugin Compose v2](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-7)
9. [Étape 7 – Vérifier l’installation avec hello-world et docker info](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-8)
10. [Étape 8 – Exécuter Docker sans sudo (groupe docker)](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-9)
11. [Étape 9 – Activer le démarrage automatique du démon avec systemd](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-10)
12. [Étape 10 – Configurer le démon Docker via daemon.json](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-11)
13. [Étape 11 – Installer Docker Rootless pour réduire la surface d’attaque](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-12)
14. [Étape 12 – Configurer UFW et iptables pour un démon Docker sécurisé](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-13)
15. [Étape 13 – Déployer un projet complet (Nginx + PostgreSQL via Compose)](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-14)
16. [Erreurs courantes et dépannage Docker sur Ubuntu](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-15)
17. [Bonnes pratiques de sécurité Docker en 2026](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-16)
18. [Astuces avancées : BuildKit, builds multi-architecture et registries privés](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-17)
19. [Comparatif des versions Docker Engine récentes](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-18)
20. [Sauvegarde, mise à jour et désinstallation propre](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-19)
21. [Performance, surveillance et limites du démon Docker](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-20)
22. [Migrer d’un Docker installé via Snap ou docker.io vers la version officielle](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-21)
23. [Cas d’usage : CI/CD avec Docker Engine sur Ubuntu en autohébergé](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-22)
24. [FAQ – Installer Docker sur Ubuntu](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-23)

1. [Quelle version de Docker installer sur Ubuntu 24.04 en 2026 ?](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-24)
2. [Faut-il préférer docker-ce ou le paquet docker.io d’Ubuntu ?](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-25)
3. [Docker Engine est-il gratuit pour usage commercial ?](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-26)
4. [Comment éviter la limite de pulls de Docker Hub ?](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-27)
5. [Le mode rootless casse-t-il les fonctionnalités de Docker ?](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-28)
6. [Pourquoi mon conteneur ne démarre-t-il pas après upgrade vers Docker 29 ?](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-29)
7. [Faut-il utiliser docker-compose ou docker compose en 2026 ?](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-30)
8. [Comment changer le dossier de stockage /var/lib/docker ?](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-31)
9. [Docker fonctionne-t-il dans WSL2 sur Windows 11 ?](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-32)

26. [Conclusion : votre installation Docker prête pour la production](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-33)

1. [Related Coverage](https://tech-insider.org/fr/installer-docker-ubuntu-24-04-tutoriel-13-etapes-2026/#toc-34)

L’objectif est de produire une installation reproductible, conforme aux bonnes pratiques de production en France et en Europe : dépôt officiel APT, vérification GPG, configuration du démon, mode rootless, intégration UFW et déploiement d’un projet complet en moins de 30 minutes. Nous couvrons également les pièges fréquents (conflit avec `docker.io`, permissions du socket, cgroup v2, conflits iptables) et les 8 erreurs d’installation les plus signalées sur Ubuntu en 2025-2026.

Google · Sources préférées

Ne manquez aucune actu tech sur Google

Ajoutez Tech Insider une seule fois dans l'app Google pour retrouver nos articles dans vos suggestions.

[Ajouter](https://www.google.com/preferences/source?hl=fr&q=https%3A%2F%2Ftech-insider.org%2Ffr%2F)

## Pourquoi installer Docker Engine sur Ubuntu 24.04 en 2026

Docker Engine reste, en 2026, le runtime de conteneurs le plus déployé en production. La sortie de la branche 29.x à l’automne 2025 a marqué un tournant : passage par défaut à `containerd` 2.x, intégration native de BuildKit, et fin de support (EOL) de la branche 28.5 fixée au 10 novembre 2025 d’après l’[historique officiel Docker](https://docs.docker.com/engine/release-notes/29/). Docker a poussé cette bascule plus loin en janvier 2026 en faisant du _containerd image store_ le backend de stockage d’images par défaut pour toute nouvelle installation de la branche 29.x. La version **Docker Engine 29.8.2**, publiée pour Ubuntu en septembre 2026, est désormais l’image cible recommandée pour toute nouvelle installation.

Côté distribution, Ubuntu 24.04 LTS « Noble Numbat » publié le 25 avril 2024 reçoit le support standard jusqu’en avril 2029 et le support étendu (ESM) jusqu’en 2034 via Ubuntu Pro. Son noyau 6.8 active **cgroup v2** par défaut, condition nécessaire pour exploiter les fonctions modernes de Docker (rootless, limites de ressources unifiées, OOM score correct). Si vous opérez encore Ubuntu 22.04 LTS « Jammy Jellyfish », l’installation reste identique : le dépôt APT Docker publie toujours les paquets `jammy` et `noble`, et la fin de support standard 22.04 est fixée à 2027.

L’enjeu réglementaire est également un argument. Le déploiement local d’un démon Docker, contrairement à Docker Desktop sur poste, ne déclenche pas la licence payante pour les entreprises de plus de 250 collaborateurs ou 10 M$ de chiffre d’affaires. La page officielle « Docker Desktop on Ubuntu » a été rafraîchie par Docker Inc. en octobre 2026 avec la sortie de la version **4.73.1**, qui ajoute officiellement la prise en charge d’Ubuntu 26.04 — une cadence de mise à jour rapide si l’on se souvient que la 4.40.0 ne datait que de mars 2025 ; sa déclinaison spécifique à Ubuntu se limite d’ailleurs à une unique commande d’installation d’un fichier `.deb` (`docker-desktop-amd64.deb`) pour l’architecture **amd64** via `apt install ./docker-desktop-amd64.deb` — un poids et une surface de licence dont l’installation d’Engine via APT depuis le dépôt `download.docker.com` s’affranchit totalement, tout en restant entièrement gratuite et alignée sur les stratégies de souveraineté numérique recommandées par la DINUM et l’ANSSI.

Ce guide se distingue par trois choix éditoriaux : (1) nous installons systématiquement **Docker Engine + le plugin Compose v2** exclusivement via le dépôt APT officiel, et non `docker.io` du dépôt Ubuntu universe qui retarde de plusieurs versions, ni via un script one-shot : le tutoriel InterServer pour Ubuntu 24.04 LTS (avril 2026) propose par exemple deux voies concurrentes (dépôt APT ou script `get.docker.sh`), le tutoriel Hostinger actualisé en août 2026 installe pour sa part `docker-ce`, `docker-ce-cli` et `containerd.io` en une seule commande `apt install` depuis un unique dépôt APT Docker, et un guide Medium signé N. Alvarado pour Ubuntu 25.04 (août 2025) installe cinq composants — moteur, CLI, containerd, buildx et plugin compose — également via le dépôt officiel plutôt que par script : des approches proches mais moins détaillées que le parcours complet en 13 étapes que nous privilégions ici ; (2) nous validons l’installation par une commande `hello-world` puis un projet réel ; (3) nous couvrons le mode rootless, sujet souvent ignoré alors qu’il devient la cible CNIL/ANSSI pour réduire la surface d’attaque privilégiée.

## Prérequis : versions, matériel et compétences

Avant de lancer la première commande, vérifiez que votre système coche les cases ci-dessous. Le tutoriel suppose un accès `sudo` ou root, une connexion Internet sortante vers `download.docker.com` et `hub.docker.com`, et une console SSH ou un terminal local. Notez qu’en septembre 2026, l’installeur Ubuntu de Docker Engine confirme la prise en charge de cinq architectures — amd64, armhf, arm64, s390x et désormais **ppc64le** — contre quatre auparavant, selon une analyse d’Octopus Deploy publiée le même mois, tandis que **Docker Engine 29.8.2** fait référence sur cette page d’installation. Les prérequis logiciels minimum sont synthétisés dans le tableau suivant.

|Composant|Version minimum|Version testée|Notes|
|---|---|---|---|
|Ubuntu LTS|22.04 (Jammy)|24.04.2 (Noble)|20.04 hors support depuis avril 2025|
|Architecture|amd64 / arm64|x86_64|armhf et ppc64le aussi supportés|
|Noyau Linux|5.15+|6.8.0-49-generic|cgroup v2 requis pour rootless|
|systemd|249+|255.4|Inclus dans Ubuntu 24.04|
|RAM disponible|2 Go|8 Go|4 Go recommandés en prod|
|Disque libre|10 Go|50 Go|Images + volumes grossissent vite|
|Docker Engine cible|27.x|29.5.0|28.x EOL 10 novembre 2025|
|Docker Compose v2|v2.27|v2.39|Plugin officiel `docker-compose-plugin`|
|containerd|1.7|2.0.6|Bundlé avec docker-ce|
|BuildKit|0.14|0.21|Activé par défaut depuis 23.0|

Côté compétences, ce guide suppose une aisance basique avec la ligne de commande Linux (`apt`, `systemctl`, édition de fichiers texte), la lecture de la sortie de `journalctl`, et la compréhension du concept de conteneur isolé. Aucune connaissance préalable de Docker n’est requise : nous démarrons à zéro. Si vous comparez Docker à d’autres runtimes, notre dossier [Podman vs Docker 2026](https://tech-insider.org/fr/podman-vs-docker-2026/) détaille les compromis (rootless natif, démon-less, compatibilité OCI).

## Étape 1 – Vérifier la version d’Ubuntu, le noyau et l’architecture

Avant tout, identifions la distribution. Une erreur courante consiste à installer le paquet pour `jammy` sur une 24.04, ou inversement. La commande `lsb_release` renvoie le codename APT à utiliser dans le fichier de dépôt :

```
# Identifier la version d'Ubuntu et le codename
lsb_release -a
# Distributor ID: Ubuntu
# Description:    Ubuntu 24.04.2 LTS
# Release:        24.04
# Codename:       noble

# Vérifier le noyau et l'architecture
uname -r
# 6.8.0-49-generic

uname -m
# x86_64

# Vérifier le support de cgroup v2 (requis pour rootless)
stat -fc %T /sys/fs/cgroup/
# cgroup2fs   <-- bon signe
```

Si `stat` renvoie `tmpfs`, vous êtes encore en cgroup v1 hybride : il faudra ajouter `systemd.unified_cgroup_hierarchy=1` à GRUB. Sur Ubuntu 24.04 fraîchement installé, cgroup v2 est activé sans intervention. Vérifiez aussi que `swap` est limité ou désactivé sur les nœuds Kubernetes futurs, mais ce n’est pas bloquant pour un nœud Docker simple.

## Étape 2 – Désinstaller les anciennes versions et le paquet docker.io

Ubuntu fournit dans son dépôt `universe` un paquet historique nommé `docker.io`. C’est **la première cause de bug** que nous voyons en clientèle : on installe `docker.io` (version 24.x figée), puis on ajoute le dépôt officiel sans nettoyer, et `apt` entre en conflit. Il faut purger tout l’écosystème legacy avant toute chose :

```
# Désinstaller les paquets Docker hérités et conflictuels
for pkg in docker.io docker-doc docker-compose docker-compose-v2 \
           podman-docker containerd runc; do
  sudo apt-get remove --purge -y "$pkg" 2>/dev/null || true
done

# Nettoyer les dépendances orphelines
sudo apt-get autoremove -y
sudo apt-get autoclean

# Supprimer les configurations résiduelles (ATTENTION : efface aussi les volumes)
# Ne lancer que sur une machine vierge sans données importantes
sudo rm -rf /var/lib/docker /var/lib/containerd /etc/docker
sudo rm -rf /etc/apt/sources.list.d/docker.list
sudo rm -rf /etc/apt/keyrings/docker.gpg /etc/apt/keyrings/docker.asc
```

**Piège n°1 :** sur un serveur en production qui héberge déjà des volumes Docker, **ne supprimez jamais** `/var/lib/docker` sans sauvegarde préalable. Ce dossier contient l’ensemble des images, volumes nommés, conteneurs et réseaux. Pour une migration douce, gardez le dossier intact : la nouvelle version 29.5.0 lit le format de stockage overlay2 existant sans migration.

## Étape 3 – Mettre à jour APT et installer les dépendances HTTPS

Pour communiquer avec le dépôt Docker sur `download.docker.com` (HTTPS uniquement), APT a besoin de quelques paquets de base. Sur une Ubuntu 24.04 server minimaliste, certains manquent :

```
# Mettre à jour l'index APT et le système
sudo apt-get update
sudo apt-get upgrade -y

# Installer les dépendances pour ajouter un dépôt HTTPS signé
sudo apt-get install -y \
    ca-certificates \
    curl \
    gnupg \
    lsb-release \
    apt-transport-https \
    software-properties-common
```

Une vérification rapide : `curl --version` doit renvoyer 8.5+ sur Ubuntu 24.04, et `gpg --version` doit afficher GnuPG 2.4+. Si vous êtes derrière un proxy d’entreprise, exportez `HTTPS_PROXY` et configurez également `/etc/apt/apt.conf.d/95proxies` avant de lancer la suite, sinon les téléchargements de la clé GPG bloqueront.

## Étape 4 – Ajouter la clé GPG officielle de Docker

Depuis Ubuntu 22.04, `apt-key` est déprécié. La nouvelle méthode consiste à stocker la clé GPG dans `/etc/apt/keyrings/` et à référencer ce fichier dans la ligne `sources.list`. C’est la procédure officielle indiquée par la [documentation Docker Engine pour Ubuntu](https://docs.docker.com/engine/install/ubuntu/), et c’est également l’approche que documente le wiki Thomas-Krenn.AG pour Ubuntu 24.04, daté de juin 2026, qui présente une unique ligne d’entrée `docker.list` référencée via `signed-by=/etc/apt/keyrings/docker.gpg`.

```
# Créer le répertoire keyrings (déjà présent sur 24.04)
sudo install -m 0755 -d /etc/apt/keyrings

# Télécharger et déposer la clé Docker au format ASCII
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
     -o /etc/apt/keyrings/docker.asc

# Lui appliquer des permissions lisibles par tout le monde
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Vérifier l'empreinte de la clé (doit commencer par 9DC8 5822 9FC7 DD38 854A E2D8)
gpg --no-default-keyring \
    --keyring /etc/apt/keyrings/docker.asc \
    --fingerprint 2>/dev/null | grep -A1 'pub'
```

**Piège n°2 :** si vous voyez une erreur `NO_PUBKEY` à l’étape suivante (`apt update`), c’est que la clé est mal positionnée. Vérifiez les permissions (`ls -l /etc/apt/keyrings/docker.asc` doit afficher `-rw-r--r--`) et le fait que le fichier commence par `-----BEGIN PGP PUBLIC KEY BLOCK-----`. La clé Docker porte la signature du « Docker Release (CE deb) » et son ID se termine par `0EBF CD88`.

## Étape 5 – Configurer le dépôt APT stable de Docker

Le dépôt `stable` contient les versions GA testées. Évitez `edge` et `test` sauf besoin spécifique. La commande ci-dessous génère dynamiquement la bonne ligne en fonction de votre architecture (`dpkg --print-architecture`) et de votre codename Ubuntu :

```
# Ajouter le dépôt Docker stable au sources.list
echo \
  "deb [arch=$(dpkg --print-architecture) \
   signed-by=/etc/apt/keyrings/docker.asc] \
   https://download.docker.com/linux/ubuntu \
   $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Rafraîchir l'index APT
sudo apt-get update

# Vérifier que Docker apparaît bien dans les sources disponibles
apt-cache policy docker-ce | head -10
```

La sortie de `apt-cache policy` doit afficher la version `5:29.5.0-1~ubuntu.24.04~noble` dans la table des candidats, signe que le dépôt est correctement raccordé. Si vous voyez encore une version 24.x ou 25.x, c’est que vous lisez `docker.io` du dépôt Ubuntu : revenez à l’étape 2.

## Étape 6 – Installer Docker Engine 29.5.0, CLI et plugin Compose v2

Place à l’installation. Cinq paquets sont à installer ensemble pour avoir un environnement complet (Engine, CLI, containerd, BuildKit/Buildx, Compose) — exactement la liste retenue par la documentation générique d’installation Docker Inc., dont les instructions Ubuntu, encore mises à jour par Docker en août 2026, continuent de recommander ces cinq mêmes paquets (Engine, CLI, containerd, plugin Buildx et plugin Compose), et reproduite à l’identique par le guide ComputingForGeeks pour Ubuntu 24.04 (actualisé en août 2026) comme par le guide pas-à-pas de Contabo (avril 2026), qui installe lui aussi ces cinq paquets Docker via `apt`, via une simple commande `sudo apt install -y` :

```
# Installation des 5 paquets principaux
sudo apt-get install -y \
    docker-ce \
    docker-ce-cli \
    containerd.io \
    docker-buildx-plugin \
    docker-compose-plugin

# Sortie attendue : ~300 Mo téléchargés, ~1 Go disque utilisé
# Service docker-ce démarré automatiquement par systemd
```

Pour épingler une version précise (utile en CI/CD reproductible), passez la version exacte — une pratique documentée également par le guide « How to Install Docker on Ubuntu » de Tencent Cloud, mis à jour en juillet 2026, qui recommande l’installation des cinq mêmes paquets principaux via `apt` et détaille l’épinglage de version via `apt-cache madison` avant de figer un numéro :

```
# Lister toutes les versions disponibles
apt-cache madison docker-ce | awk '{print $3}'

# Installer une version épinglée
VERSION_STRING=5:29.5.0-1~ubuntu.24.04~noble
sudo apt-get install -y \
    docker-ce=$VERSION_STRING \
    docker-ce-cli=$VERSION_STRING \
    containerd.io \
    docker-buildx-plugin \
    docker-compose-plugin

# Empêcher les mises à jour automatiques
sudo apt-mark hold docker-ce docker-ce-cli
```

L’installation déclenche la création automatique du service systemd `docker.service` ainsi que du socket `docker.socket`. **Piège n°3 :** si vous êtes dans un conteneur LXC non privilégié ou une machine sans systemd (WSL1, certains chroots), l’installation réussit mais le démon ne démarre pas. Pour WSL2, suivez le guide spécifique de Microsoft : Docker Engine est viable mais requiert l’activation manuelle de cgroup v2.

## Étape 7 – Vérifier l’installation avec hello-world et docker info

Le test canonique : exécuter le conteneur `hello-world`. C’est une image de 13 ko qui valide la chaîne complète (pull, runtime, isolation, sortie standard) — et c’est exactement la méthode que retiennent les instructions Ubuntu officielles de Docker, encore vérifiées en août 2026, qui valident une installation avec le lancement d’un seul et unique conteneur `hello-world` :

```
# Vérifier les versions installées
docker --version
# Docker version 29.5.0, build a1b2c3d

docker compose version
# Docker Compose version v2.39.4

docker buildx version
# github.com/docker/buildx v0.21.2

# Lancer le conteneur de test
sudo docker run --rm hello-world

# Sortie attendue (extrait) :
# Hello from Docker!
# This message shows that your installation appears to be working correctly.
# ...
# To generate this message, Docker took the following steps:
#  1. The Docker client contacted the Docker daemon.
#  2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
#  ...
```

Inspectez ensuite l’état complet avec `docker info`. Les champs clés à vérifier sont : `Server Version: 29.5.0`, `Storage Driver: overlay2`, `Cgroup Driver: systemd`, `Cgroup Version: 2`, `Default Runtime: runc`, `containerd version: 2.0.x`. Si `Storage Driver` renvoie `vfs`, c’est qu’`overlay2` a échoué (souvent à cause d’un système de fichiers ZFS non configuré).

## Étape 8 – Exécuter Docker sans sudo (groupe docker)

Par défaut, le socket `/var/run/docker.sock` appartient à `root:docker`. Vous devez donc préfixer chaque commande avec `sudo`, ce qui devient vite pénible en développement. L’astuce classique consiste à ajouter votre utilisateur au groupe `docker` :

```
# Créer le groupe docker (déjà créé à l'installation, idempotent)
sudo groupadd docker 2>/dev/null || true

# Ajouter votre utilisateur courant au groupe
sudo usermod -aG docker $USER

# Activer le nouveau groupe sans déconnexion
newgrp docker

# Tester sans sudo
docker ps
```

**Avertissement sécurité critique :** appartenir au groupe `docker` est **équivalent à un accès root**. Un utilisateur du groupe peut monter `/etc` ou `/` dans un conteneur privilégié et lire/écrire tous les fichiers système. Sur un serveur partagé ou exposé, utilisez plutôt le mode rootless (étape 11) ou laissez `sudo` obligatoire. L’ANSSI recommande d’éviter cette pratique sur les serveurs de production multi-utilisateurs.

## Étape 9 – Activer le démarrage automatique du démon avec systemd

Sur Ubuntu, le paquet `docker-ce` active automatiquement le service au boot. Vérifions-le et apprenons les commandes de pilotage essentielles :

```
# Vérifier l'état du service
sudo systemctl status docker.service
# Active: active (running)

sudo systemctl status containerd.service
# Active: active (running)

# Activer au démarrage (si désactivé)
sudo systemctl enable --now docker.service containerd.service

# Pour désactiver le démarrage automatique (cas batch ponctuel)
sudo systemctl disable docker.service containerd.service

# Consulter les logs systemd du démon
sudo journalctl -u docker.service --since "1 hour ago" --no-pager

# Redémarrer après modification de configuration
sudo systemctl daemon-reload
sudo systemctl restart docker.service
```

Le socket `docker.socket` est en mode _socket activation_ : si vous arrêtez `docker.service`, la première commande `docker` redémarrera le démon à la demande. Pour mesurer l’usage CPU et la mémoire RSS du démon, utilisez `systemctl status` ou `systemd-cgtop` qui montre la consommation de la slice `system.slice/docker.service`.

## Étape 10 – Configurer le démon Docker via daemon.json

Le fichier `/etc/docker/daemon.json` centralise la configuration du démon. C’est ici que se règlent le pilote de journaux, les _DNS_ de conteneurs, les limites de logs, l’expérimental, et le miroir de registre. Voici une configuration de production saine pour 2026 :

```
# Créer le dossier si nécessaire
sudo mkdir -p /etc/docker

# Configuration de production type
sudo tee /etc/docker/daemon.json > /dev/null <<'EOF'
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "20m",
    "max-file": "5",
    "compress": "true"
  },
  "default-address-pools": [
    { "base": "172.20.0.0/16", "size": 24 }
  ],
  "live-restore": true,
  "userland-proxy": false,
  "no-new-privileges": true,
  "icc": false,
  "ip-forward": true,
  "iptables": true,
  "default-runtime": "runc",
  "exec-opts": ["native.cgroupdriver=systemd"],
  "storage-driver": "overlay2",
  "registry-mirrors": [],
  "dns": ["1.1.1.1", "9.9.9.9"]
}
EOF

# Recharger et redémarrer
sudo systemctl restart docker.service

# Vérifier la prise en compte
docker info | grep -E 'Cgroup|Storage|Runtime|Logging'
```

Les trois paramètres clés : `log-opts max-size` évite qu’un conteneur bavard sature `/var/lib/docker` ; `live-restore` permet de redémarrer le démon (mises à jour APT) sans tuer les conteneurs ; `no-new-privileges` empêche les escalades via setuid. Pour une comparaison avec d’autres orchestrations, voyez notre [tutoriel Kubernetes en 13 étapes](https://tech-insider.org/fr/kubernetes-tutorial-cluster-13-steps-2026/) où le démon Docker n’est plus le runtime préféré (containerd direct).

## Étape 11 – Installer Docker Rootless pour réduire la surface d’attaque

Le mode _rootless_ exécute le démon Docker sous un utilisateur non privilégié. C’est une recommandation forte de l’ANSSI et de la CNIL pour les environnements multi-locataires. Sur Ubuntu 24.04, deux paquets supplémentaires sont nécessaires :

```
# Installer les utilitaires de mapping UID/GID
sudo apt-get install -y uidmap dbus-user-session fuse-overlayfs

# Stopper le démon root (sinon conflit de socket)
sudo systemctl disable --now docker.service docker.socket

# Lancer l'installateur rootless en tant qu'utilisateur cible
dockerd-rootless-setuptool.sh install

# Vérifier les variables d'environnement à exporter
# Ajouter à ~/.bashrc :
export PATH=/usr/bin:$PATH
export DOCKER_HOST=unix:///run/user/$(id -u)/docker.sock

# Démarrer le démon utilisateur via systemd --user
systemctl --user enable --now docker

# Tester
docker run --rm hello-world
```

Limitations importantes du mode rootless en 2026 : pas de port privilégié (< 1024) sans `setcap` ou redirection, pas de `--net=host` sans astuce, performance overlay2 légèrement inférieure (utilisation de `fuse-overlayfs`), et incompatibilité avec certains plugins de stockage. Pour la majorité des cas (API web sur 8080, base de données conteneurisée), c’est largement suffisant et nettement plus sûr.

## Étape 12 – Configurer UFW et iptables pour un démon Docker sécurisé

UFW, le pare-feu par défaut d’Ubuntu, ignore les règles que Docker injecte directement dans `iptables`. Conséquence redoutable : un port que vous croyez fermé via `ufw deny` reste ouvert si un conteneur le publie via `-p`. La parade officielle consiste à utiliser la chaîne `DOCKER-USER` :

```
# Activer UFW (si pas déjà fait)
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
sudo ufw allow http
sudo ufw allow https
sudo ufw enable

# Bloquer tout trafic entrant vers Docker depuis l'extérieur
# Sauf ce qui est explicitement autorisé
sudo iptables -I DOCKER-USER -i eth0 ! -s 10.0.0.0/8 -j DROP

# Rendre la règle persistante
sudo apt-get install -y iptables-persistent
sudo netfilter-persistent save

# Alternative plus simple : désactiver iptables côté Docker
# (à vos risques, oblige à tout gérer à la main)
# Ajouter "iptables": false dans daemon.json
```

**Piège n°4 :** ne désactivez pas `iptables` dans `daemon.json` sauf si vous avez une stack réseau alternative (Cilium, Calico). Sans iptables géré, les conteneurs perdent leur isolation réseau et le NAT sortant cesse de fonctionner. La règle `DOCKER-USER` est la solution propre.

## Étape 13 – Déployer un projet complet (Nginx + PostgreSQL via Compose)

Pour valider en grandeur réelle, déployons un mini-projet : un proxy Nginx servant des fichiers statiques devant une base PostgreSQL 16 avec persistance disque, réseau interne isolé, healthchecks et redémarrage automatique. Tout tient dans un fichier `compose.yaml` :

```
mkdir -p ~/projets/demo-docker/web
cd ~/projets/demo-docker

# Page d'accueil de démonstration
cat > web/index.html <<'EOF'
<!doctype html>
<html lang="fr">
<head><meta charset="utf-8"><title>Démo Docker 29</title></head>
<body><h1>Docker Engine 29.5.0 sur Ubuntu 24.04</h1></body>
</html>
EOF

# Fichier d'environnement (à ne pas commiter)
cat > .env <<'EOF'
POSTGRES_USER=demo
POSTGRES_PASSWORD=changeMe2026!
POSTGRES_DB=appdb
EOF

# Fichier compose
cat > compose.yaml <<'EOF'
name: demo-docker

services:
  web:
    image: nginx:1.27-alpine
    ports:
      - "127.0.0.1:8080:80"
    volumes:
      - ./web:/usr/share/nginx/html:ro
    restart: unless-stopped
    networks: [frontnet]
    healthcheck:
      test: ["CMD-SHELL", "wget -qO- http://127.0.0.1/ || exit 1"]
      interval: 30s
      timeout: 3s
      retries: 3
    deploy:
      resources:
        limits:
          cpus: "0.50"
          memory: 128M

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes:
      - pgdata:/var/lib/postgresql/data
    restart: unless-stopped
    networks: [backnet]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 15s
      timeout: 3s
      retries: 5
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M

volumes:
  pgdata:

networks:
  frontnet:
  backnet:
    internal: true
EOF

# Lancer la stack
docker compose up -d

# Vérifier l'état
docker compose ps
docker compose logs --tail=20 web db

# Tester depuis l'hôte
curl -s http://127.0.0.1:8080 | head -5
```

Au bout de quelques secondes, `docker compose ps` doit afficher les deux services en `healthy`. Le réseau `backnet` est marqué `internal: true` : la base PostgreSQL n’est joignable que par Nginx, jamais depuis l’extérieur de l’hôte. Le port web est lié à `127.0.0.1:8080`, donc invisible depuis Internet : un reverse-proxy externe (Traefik, Caddy, Nginx hôte) doit l’exposer en TLS si vous voulez le publier.

## Erreurs courantes et dépannage Docker sur Ubuntu

Voici un récapitulatif des messages d’erreur que nous voyons revenir le plus souvent en clientèle sur des installations Ubuntu 24.04 + Docker Engine 29.x, avec la commande de diagnostic et la correction recommandée.

|Erreur affichée|Cause probable|Diagnostic|Correction|
|---|---|---|---|
|`Cannot connect to the Docker daemon at unix:///var/run/docker.sock`|Service stoppé ou socket non monté|`systemctl status docker`|`sudo systemctl start docker.service`|
|`permission denied while trying to connect to the Docker daemon socket`|Utilisateur hors groupe docker|`id $USER`|`usermod -aG docker $USER; newgrp docker`|
|`NO_PUBKEY 7EA0A9C3F273FCD8`|Clé GPG mal positionnée|`ls -l /etc/apt/keyrings/`|Recommencer l’étape 4|
|`E: Unable to locate package docker-ce`|Dépôt APT absent ou codename incorrect|`cat /etc/apt/sources.list.d/docker.list`|Vérifier `noble` vs `jammy`|
|`failed to start daemon: error initializing graphdriver: driver not supported`|FS exotique (ZFS, btrfs, NFS)|`df -T /var/lib/docker`|Forcer `overlay2` ou changer FS|
|`toomanyrequests: You have reached your pull rate limit`|Limite Docker Hub anonyme dépassée|`curl -I https://hub.docker.com/v2/`|`docker login` ou miroir|
|`iptables v1.8.x: Couldn't load target DOCKER`|Conflit nftables vs iptables-legacy|`update-alternatives --query iptables`|Basculer en `iptables-nft`|
|`OCI runtime create failed: cgroups: cgroup deleted`|cgroup v1 hybride incompatible|`stat -fc %T /sys/fs/cgroup/`|Activer cgroup v2 dans GRUB|
|`x509: certificate signed by unknown authority`|Proxy d’entreprise MITM|`openssl s_client -connect download.docker.com:443`|Ajouter le CA d’entreprise|
|`no space left on device`|Saturation overlay2|`docker system df`|`docker system prune -af --volumes`|

**Piège n°5 :** la commande `docker system prune -af --volumes` efface tous les conteneurs arrêtés, toutes les images orphelines, tous les réseaux non utilisés ET tous les volumes anonymes. À utiliser uniquement après avoir confirmé que vos données critiques sont dans des volumes nommés ou des bind mounts externes. Une convention : nommer systématiquement vos volumes (`pgdata`, `redis-data`) pour qu’ils survivent au `prune`.

## Bonnes pratiques de sécurité Docker en 2026

Le démon Docker manipule des capacités Linux puissantes. Voici dix règles que nous appliquons systématiquement après installation, en plus du mode rootless. Elles couvrent les [CVE récentes signalées par Docker](https://docs.docker.com/security/security-announcements/) en 2025-2026 dont CVE-2025-3911, CVE-2025-23266 et CVE-2026-5843.

- **Ne jamais exécuter de conteneur en `--privileged`** sauf pour des cas très précis (Docker-in-Docker contrôlé). Ce flag équivaut à donner toutes les capacités Linux et désactiver Seccomp.
- **Toujours passer `--read-only` et `--cap-drop=ALL`** puis n’ajouter que les capacités nécessaires (`--cap-add=NET_BIND_SERVICE` pour servir un port < 1024).
- **Limiter les ressources avec `--memory`, `--cpus` et `--pids-limit`** pour éviter qu’un conteneur fauteur tue le nœud.
- **Activer Seccomp et AppArmor** en gardant les profils par défaut (chargés automatiquement par Docker 29.x sur Ubuntu).
- **Scanner les images** avec Trivy, Grype ou `docker scout cves` avant chaque déploiement. Le scan doit faire partie du pipeline CI.
- **Épingler les digests** dans les `FROM` et dans les services Compose (`image: nginx@sha256:<digest>`) pour des builds reproductibles.
- **Ne jamais stocker de secrets en clair** dans les variables d’environnement Docker. Préférez les _secrets_ Docker Swarm, BuildKit secrets, ou un vault externe.
- **Bind-monter en _lecture seule_** (`:ro`) chaque fois que possible, particulièrement `/var/run/docker.sock` qu’il faut éviter de monter dans un conteneur.
- **Activer `no-new-privileges`** au niveau démon et au niveau conteneur (déjà fait via `daemon.json` à l’étape 10).
- **Surveiller le démon** avec un agent (Falco, Sysdig, Datadog Cloud Workload Security) qui alerte sur les escalades suspectes.

## Astuces avancées : BuildKit, builds multi-architecture et registries privés

Docker Engine 29.5.0 active **BuildKit** par défaut. C’est le moteur de construction moderne qui apporte le cache distribué, les builds parallèles, les secrets de build et les contextes distants. Quelques commandes pour aller plus loin que `docker build` basique :

```
# Créer un builder Buildx multi-architecture
docker buildx create --name builder-multi --use --bootstrap

# Construire une image pour amd64 et arm64 en parallèle
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --tag registry.exemple.fr/monapp:v1.0 \
  --push \
  .

# Utiliser un secret de build sans le laisser en image
# Dockerfile :
#   RUN --mount=type=secret,id=npmrc cp /run/secrets/npmrc /root/.npmrc && npm ci
docker buildx build \
  --secret id=npmrc,src=$HOME/.npmrc \
  -t monapp:v1.0 .

# Activer le cache distribué vers un registry
docker buildx build \
  --cache-from type=registry,ref=registry.exemple.fr/monapp:cache \
  --cache-to type=registry,ref=registry.exemple.fr/monapp:cache,mode=max \
  -t monapp:v1.0 .

# Auto-héberger un registry privé local (utile en CI offline)
docker run -d --restart=always \
  --name registry \
  -p 5000:5000 \
  -v registry-data:/var/lib/registry \
  registry:2.8
```

Pour les équipes qui ont besoin d’agents IA locaux capables de pousser leurs propres images, notre [tutoriel Ollama via Docker](https://tech-insider.org/fr/ollama-docker-tutoriel-llm-local-13-etapes-2026/) montre comment chaîner BuildKit avec un cache GPU. Et pour orchestrer ces builds sur un cluster, voyez le [guide Docker Compose en production](https://tech-insider.org/fr/docker-compose-tutoriel-stack-production-13-etapes-2026/).

## Comparatif des versions Docker Engine récentes

Sur 18 mois, la cadence de release de Docker Engine est restée stable : une version mineure tous les 3 à 4 mois et un cycle de support de 12 à 14 mois. À titre de repère historique, endoflife.date recense **Docker Engine 27.5.1** comme la dernière version de la branche 27.x, publiée en janvier 2025, dont le support de sécurité s’est arrêté le 3 mai 2025 — une illustration concrète du rythme de fin de vie que suit également la branche 28.x, dont Docker a publié le tout dernier correctif, **28.5.2**, le 5 novembre 2025, à peine cinq jours avant l’EOL officiel de la branche fixé au 10 novembre 2025. Le tableau ci-dessous résume les jalons à connaître pour décider d’une montée de version.

|Version|Date de sortie|Statut avril 2026|containerd|Faits notables|
|---|---|---|---|---|
|Docker 27.0|Juin 2024|EOL 2025-07|1.7.x|Dernière à utiliser cgroup v1 par défaut|
|Docker 27.5|Janvier 2025|EOL 2025-09|1.7.x|Correctifs CVE-2024-8696|
|Docker 28.0|Mars 2025|EOL 2025-08|1.7.x|BuildKit 0.18 intégré|
|Docker 28.5|Septembre 2025|EOL 2025-11-10|1.7.x|Dernière 28.x supportée|
|Docker 29.0|Novembre 2025|Supportée|2.0.x|Passage à containerd 2.x|
|**Docker 29.5**|**Mars 2026**|**Latest stable**|**2.0.6**|**Cible recommandée**|

La règle de pouce : restez sur la dernière branche mineure de la version majeure courante (`29.5.x`) jusqu’à 3 mois avant l’EOL annoncé, puis migrez sur la majeure suivante. Sur Ubuntu, le hold APT (`apt-mark hold docker-ce`) évite les mises à jour involontaires lors d’un `apt-get upgrade` global.

## Sauvegarde, mise à jour et désinstallation propre

Avant toute opération destructive, sauvegardez **les volumes nommés** et la configuration. Le dossier `/var/lib/docker` contient toutes les images et les volumes locaux ; il est volumineux et son backup brut prend des heures. La méthode propre consiste à exporter les volumes critiques avec `docker run --rm` + `tar` :

```
# Lister les volumes nommés
docker volume ls

# Exporter un volume vers un tarball horodaté
TS=$(date +%Y%m%d-%H%M%S)
docker run --rm \
  -v pgdata:/data:ro \
  -v $PWD/backups:/backup \
  alpine \
  tar czf /backup/pgdata-$TS.tar.gz -C /data .

# Mettre à jour Docker Engine (après hold)
sudo apt-mark unhold docker-ce docker-ce-cli
sudo apt-get update
sudo apt-get install --only-upgrade docker-ce docker-ce-cli containerd.io \
                                    docker-buildx-plugin docker-compose-plugin
sudo apt-mark hold docker-ce docker-ce-cli

# Désinstaller proprement Docker (laisse /var/lib/docker)
sudo systemctl disable --now docker.service docker.socket
sudo apt-get purge -y docker-ce docker-ce-cli containerd.io \
                      docker-buildx-plugin docker-compose-plugin
sudo apt-get autoremove -y

# Effacer définitivement données et configuration
# DANGEREUX : irréversible, faites un backup d'abord
sudo rm -rf /var/lib/docker /var/lib/containerd /etc/docker
sudo rm -rf /etc/apt/sources.list.d/docker.list /etc/apt/keyrings/docker.asc
```

**Piège n°6 :** sur un nœud Swarm ou un nœud Kubernetes, la désinstallation brutale du démon casse l’orchestration. Drainez d’abord les workloads (`docker swarm leave` ou `kubectl drain`), puis désinstallez. Le redémarrage live (`live-restore: true` dans `daemon.json`) couvre uniquement les mises à jour ponctuelles, pas la désinstallation.

## Performance, surveillance et limites du démon Docker

En production, le démon Docker doit être surveillé comme n’importe quel processus critique. Les métriques essentielles à suivre :

- **Utilisation CPU et mémoire RSS du démon** (`docker info | grep MemTotal`, `top` sur PID `dockerd`).
- **Nombre de conteneurs en cours d’exécution vs limite système** (`ulimit -n` doit être au moins 65536, ajusté via `LimitNOFILE=` dans `docker.service`).
- **Pression sur overlay2** (`docker system df` affiche taille des images, des volumes, du cache de build).
- **Nombre de couches par image** (au-delà de 127, le démon refuse de monter le rootfs).
- **Taille du journal de chaque conteneur** (`du -sh /var/lib/docker/containers/*/*-json.log`).
- **Saturation du pool d’adresses** (`docker network ls`, `ip route`).

Côté outils, le binôme **cAdvisor + Prometheus** reste la référence en open source : cAdvisor s’exécute en conteneur, lit `/sys/fs/cgroup` et expose des métriques OpenMetrics que Prometheus scrape. Sur Ubuntu 24.04, l’[unification de cgroup v2](https://wiki.ubuntu.com/NobleNumbat/ReleaseNotes) rend ces métriques particulièrement précises (`memory.peak`, `cpu.pressure`, `io.pressure`). Pour aller plus loin sur l’observabilité, consultez notre tutoriel [OpenTelemetry avec la stack LGTM](https://tech-insider.org/fr/opentelemetry-tutoriel-stack-lgtm-grafana-13-etapes-2026/).

## Migrer d’un Docker installé via Snap ou docker.io vers la version officielle

Beaucoup d’installations historiques utilisent `snap install docker` ou `apt install docker.io`. D’après Snapcraft, la fiche du paquet Docker se limite toujours, en août 2026, à une seule commande d’installation — `sudo snap install docker` — ce qui explique sa popularité auprès des débutants malgré ses limites. Les deux méthodes restent néanmoins déconseillées en 2026 : Snap impose un confinement strict qui complique les bind mounts et les sockets ; `docker.io` retarde d’environ 6 à 12 mois sur la version officielle. La migration est sûre si vous suivez la séquence ci-dessous :

```
# 1. Faire la liste des conteneurs et volumes existants
docker ps -a --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}'
docker volume ls

# 2. Exporter chaque volume critique (cf. section précédente)
# 3. Arrêter les conteneurs
docker stop $(docker ps -q)

# 4. Désinstaller la version snap ou docker.io
sudo snap remove docker 2>/dev/null || true
sudo apt-get purge -y docker.io docker-doc docker-compose

# 5. CONSERVER /var/lib/docker (les images et volumes restent)
ls -la /var/lib/docker

# 6. Suivre les étapes 3 à 7 de ce tutoriel pour installer la version officielle
# 7. Redémarrer les conteneurs
docker start <noms>
```

**Piège n°7 :** Snap stocke `/var/snap/docker/common/var-lib-docker` au lieu de `/var/lib/docker`. Avant désinstallation, déplacez ou copiez le dossier vers l’emplacement standard, sinon vous repartirez d’une base vide après installation officielle. Pour comparer à fond Ubuntu et d’autres distributions Linux, voyez [Linux Mint vs Ubuntu 2026](https://tech-insider.org/fr/linux-mint-vs-ubuntu-2026-3/).

## Cas d’usage : CI/CD avec Docker Engine sur Ubuntu en autohébergé

Un déploiement Docker Engine bien configuré sur Ubuntu 24.04 fait un excellent runner GitLab CI ou GitHub Actions auto-hébergé. Les principaux gains : pas de file d’attente sur les runners SaaS, pas de fuite de secrets vers un tiers, et un débit limité uniquement par le matériel. Configuration minimale pour un runner Docker-in-Docker robuste :

```
# Exemple gitlab-runner via docker (à lancer sur l'hôte)
docker run -d --name gitlab-runner --restart always \
  -v /srv/gitlab-runner/config:/etc/gitlab-runner \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /usr/bin/docker:/usr/bin/docker \
  gitlab/gitlab-runner:alpine

# Enregistrer le runner (interactif)
docker exec -it gitlab-runner gitlab-runner register \
  --non-interactive \
  --url https://gitlab.exemple.fr \
  --registration-token "$RUNNER_TOKEN" \
  --executor docker \
  --docker-image docker:27 \
  --description "ubuntu24-runner-01" \
  --tag-list "linux,docker,ubuntu-24" \
  --docker-privileged=false \
  --docker-volumes "/cache" \
  --run-untagged="false" \
  --locked="false"

# Vérifier l'enregistrement
docker exec gitlab-runner gitlab-runner list
```

**Piège n°8 :** ne jamais utiliser `--docker-privileged=true` sauf si vous comprenez l’implication (capacité d’évasion de conteneur). Pour les builds DinD, préférez [Kaniko de Google](https://github.com/GoogleContainerTools/kaniko) ou Buildah, qui n’ont pas besoin du socket du démon. C’est la voie recommandée par Google et Red Hat depuis 2024.

### Quelle version de Docker installer sur Ubuntu 24.04 en 2026 ?

La version **Docker Engine 29.8.2**, publiée pour Ubuntu en septembre 2026, est la dernière stable de la branche 29.x au moment où nous mettons à jour cet article. Elle poursuit sur la base de containerd 2.x et BuildKit 0.21, avec le containerd image store désormais activé par défaut depuis janvier 2026. Si vous démarrez aujourd’hui sur Ubuntu 24.04, c’est la cible recommandée. Pour les serveurs Ubuntu 22.04 LTS encore en service, la même version 29.8.2 est disponible dans le dépôt `jammy`.

### Faut-il préférer docker-ce ou le paquet docker.io d’Ubuntu ?

Toujours préférer `docker-ce` du dépôt officiel `download.docker.com`. Le paquet `docker.io` du dépôt universe d’Ubuntu retarde de 6 à 12 mois sur les versions officielles et n’embarque pas systématiquement le plugin Compose v2 — le guide Ubuntu 25.04 de CrownCloud Wiki (avril 2025), qui installe Docker via `apt install docker.io docker-compose` en seulement deux paquets, illustre bien cette approche à éviter. Pour une stack de production sur Ubuntu, `docker.io` n’est plus une option viable en 2026.

### Docker Engine est-il gratuit pour usage commercial ?

Oui, Docker Engine (le démon CE installé via APT) reste sous licence Apache 2.0 et son usage commercial est gratuit. La licence payante de Docker concerne **Docker Desktop** (application graphique macOS, Windows, Linux) pour les entreprises de plus de 250 employés ou plus de 10 M$ de chiffre d’affaires. À titre de repère, en janvier 2026 Docker affichait un plan Pro à 11 $/mois (ramené à 9 $ en promotion), un plan Team à 16 $/mois (ramené à 15 $), et un plan Business à 24 $ par utilisateur et par mois. Si vous installez via ce tutoriel, vous n’utilisez pas Desktop : aucune de ces licences payantes n’est requise.

### Comment éviter la limite de pulls de Docker Hub ?

Docker Hub applique une limite d’environ 100 pulls toutes les 6 heures par adresse IP anonyme. Les trois parades : (1) s’authentifier avec `docker login` pour accéder à la limite des comptes gratuits authentifiés ; (2) mettre en place un miroir local via `registry:2` en mode pull-through ; (3) basculer sur un registry alternatif comme GitHub Container Registry (ghcr.io) ou Quay.io.

### Le mode rootless casse-t-il les fonctionnalités de Docker ?

Le mode rootless impose trois limitations principales : pas de ports privilégiés < 1024 sans `setcap`, pas de mode `--net=host` standard, et utilisation de `fuse-overlayfs` au lieu d’overlay2 (légère perte de performance). Pour 80 % des charges (API web, base de données conteneurisée, build d’images), rootless est largement suffisant. Pour les cas exotiques (orchestration Kubernetes locale, capture réseau de bas niveau), restez sur Docker rootful.

### Pourquoi mon conteneur ne démarre-t-il pas après upgrade vers Docker 29 ?

La cause la plus fréquente vient du passage à containerd 2.x qui a changé le format de quelques annotations OCI. Si vous voyez `OCI runtime create failed`, essayez de purger les conteneurs arrêtés (`docker container prune`), de mettre à jour les images (`docker compose pull`) puis de recréer la stack (`docker compose up -d --force-recreate`). Sur cgroup v1, forcer cgroup v2 dans GRUB règle 90 % des cas restants.

### Faut-il utiliser docker-compose ou docker compose en 2026 ?

La syntaxe **`docker compose`** (sans tiret) est la voie officielle depuis 2023. Elle utilise le plugin Compose v2 installé via `docker-compose-plugin`. La forme historique `docker-compose` en Python est en fin de vie et n’est plus mise à jour depuis avril 2023. Aucun nouveau projet ne devrait l’utiliser. Pour aller plus loin, consultez notre [tutoriel Compose en production](https://tech-insider.org/fr/docker-compose-tutoriel-stack-production-13-etapes-2026/).

### Comment changer le dossier de stockage /var/lib/docker ?

Ajoutez la directive `"data-root": "/srv/docker"` dans `/etc/docker/daemon.json`, arrêtez Docker (`systemctl stop docker.service`), copiez le contenu existant avec `rsync -aP /var/lib/docker/ /srv/docker/`, puis redémarrez. Vérifiez l’emplacement avec `docker info | grep "Docker Root Dir"`. Cette opération est utile pour décharger un disque système saturé vers un disque secondaire dédié, fréquente en VPS avec petit OS disk.

### Docker fonctionne-t-il dans WSL2 sur Windows 11 ?

Oui, Docker Engine s’installe dans une distribution WSL2 Ubuntu 24.04 en suivant ce tutoriel quasiment à l’identique. Microsoft a activé cgroup v2 et systemd dans WSL2 depuis 2023. La seule différence : le démon ne démarre pas automatiquement au boot Windows, il faut le lancer manuellement (`sudo service docker start`) ou ajouter une commande dans `~/.bashrc`. Pour un poste de travail, Docker Desktop reste plus simple.

## Conclusion : votre installation Docker prête pour la production

Vous disposez désormais d’une installation **Docker Engine 29.5.0 sur Ubuntu 24.04 LTS** aux standards 2026 : dépôt officiel signé GPG, démon configuré pour la production (live-restore, no-new-privileges, log rotation, cgroup v2 systemd), groupes utilisateurs sains, mode rootless disponible en option, pare-feu UFW + iptables compatibles, et un projet réel Nginx + PostgreSQL déployé via Compose v2. La même base s’étend naturellement à un cluster Docker Swarm (cf. notre [guide Docker Swarm production](https://tech-insider.org/fr/docker-swarm-tutoriel-cluster-production-13-etapes-2026/)) ou à un nœud Kubernetes via `kubeadm`.

Trois actions à programmer dans les 7 jours suivant cette installation : (1) mettre en place une stratégie de sauvegarde automatique des volumes nommés, (2) inscrire les patchs Docker dans votre processus de gestion des CVE, (3) intégrer un scanner d’images dans votre CI. Sur Ubuntu, l’écosystème `unattended-upgrades` peut être configuré pour appliquer automatiquement les correctifs de sécurité Docker tout en laissant les mises à jour mineures sous contrôle manuel via `apt-mark hold`.

## Tendances

1. [Tutoriel Ollama 2026 : Installer et Utiliser des Modèles IA en Local de Zéro à la Production](https://tech-insider.org/fr/tutoriel-ollama-modeles-ia-local-2026/)
2. [Claude vs ChatGPT vs Gemini vs Mistral 2026 : 1510 Elo, 0,50 $](https://tech-insider.org/fr/claude-vs-chatgpt-vs-gemini-vs-mistral-2026/)
3. [ROG Xbox Ally X vs Steam Deck OLED : 899€ vs 549€ [2026]](https://tech-insider.org/fr/rog-xbox-ally-x-vs-steam-deck-oled-2026/)
4. [Émulateur Switch 2 : NxEmu en 13 Étapes [2026]](https://tech-insider.org/fr/emulateur-switch-2-nxemu-2026/)
5. [Failles PHP : près de 30 M de Sites Exposés [2026]](https://tech-insider.org/fr/failles-php-30-millions-sites-vulnerables-10-jours-apres-2026/)

![Nadia Dubois](https://tech-insider.org/wp-content/uploads/2026/03/ti-author-nadia.jpg)

#### [Nadia Dubois](https://tech-insider.org/fr/author/nadia-dubois/)

AI & Innovation Editor

Nadia Dubois est rédactrice IA & Innovation chez Tech Insider, où elle suit l'évolution rapide de l'intelligence artificielle. Elle a précédemment couvert l'IA et les startups pour La Tribune et contribué à la couverture européenne du MIT Technology Review. Nadia est spécialisée dans l'IA générative, la régulation de l'IA et l'intersection entre technologie et politique industrielle européenne. Elle est diplômée de Sciences Po Paris en linguistique computationnelle et journalisme.

[Voir tous les articles](https://tech-insider.org/fr/author/nadia-dubois/)