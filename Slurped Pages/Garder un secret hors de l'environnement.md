---
link: https://www.stephane-robert.info/docs/conteneurs/moteurs-conteneurs/docker/secrets/
byline: Stéphane Robert
site: Stéphane ROBERT - DevSecOps Website
date: 2025-04-02T02:00
excerpt: "Fournir un secret à un conteneur Docker 29.9.2 par un fichier monté en lecture seule plutôt que par -e : docker inspect, /proc/1/environ, _FILE et Compose."
twitter: https://twitter.com/@stephane_robert
slurped: 2026-11-14T19:38
title: Garder un secret hors de l'environnement
tags:
  - docker
  - secret
---

Un mot de passe de base de données passé à un conteneur avec `docker run -e` se lit ensuite dans `docker inspect`, dans l'environnement du processus principal et sur le disque de l'hôte. Cette leçon vous apprend à fournir le même secret par un fichier monté en lecture seule, à vérifier qu'il a disparu de la configuration et de l'environnement du conteneur, à utiliser la convention `_FILE` des images officielles et un secret Compose de type `file`, puis à nommer ce que ce montage ne protège toujours pas. Les mesures décrites viennent d'un hôte Debian 13 avec [Docker](https://www.stephane-robert.info/docs/conteneurs/moteurs-conteneurs/docker/) Engine 29.9.2 et Compose 5.6.1.

Un **secret** est ici toute valeur dont la lecture donne un pouvoir : un mot de passe, une clé d'API, un jeton. Une **variable d'environnement** est une paire nom et valeur que Docker place dans l'environnement du processus principal du conteneur (le PID 1). Le **démon** Docker est le service qui crée les conteneurs et conserve leur configuration, et `docker inspect` est la commande qui affiche cette configuration complète.

- Vous montrez où un secret passé par `-e` reste lisible : `docker inspect`, `/proc/1/environ` et le disque de l'hôte.
- Vous fournissez le même secret par un fichier monté en lecture seule, et vous prouvez qu'il n'apparaît plus dans la configuration ni dans l'environnement du conteneur.
- Vous utilisez la convention `_FILE` d'une image officielle pour que l'application lise le fichier elle-même.
- Vous déclarez un secret Compose de type `file` et vous dites ce qu'il crée réellement dans le conteneur.
- Vous diagnostiquez un secret illisible (droits, source absente) et vous nommez les lecteurs que cette méthode n'empêche pas.

- [Décrire une application avec Compose](https://www.stephane-robert.info/docs/conteneurs/orchestrateurs/docker-compose/) : le fichier `compose.yaml` et `docker compose up`, que la section Compose de cette leçon réutilise.
- [Volumes Docker](https://www.stephane-robert.info/docs/conteneurs/moteurs-conteneurs/docker/volumes/) pour la notion de montage bind (un fichier ou un dossier de l'hôte visible dans le conteneur), et la leçon [Inspecter un conteneur](https://www.stephane-robert.info/docs/conteneurs/moteurs-conteneurs/docker/inspecter-un-conteneur/) pour le format `-f` de `docker inspect`.
- Un hôte [Linux](https://www.stephane-robert.info/docs/admin-serveurs/linux/) avec Docker Engine 29.9.2 et un utilisateur membre du groupe `docker`. Les commandes sont écrites pour [bash](https://www.stephane-robert.info/docs/admin-serveurs/linux/fondamentaux/efficace-shell/bash/).

Les exemples utilisent des valeurs fictives (`ambre-7731-cobalt`) et une image Alpine épinglée. Tous les objets créés portent le préfixe `sec-` et vivent dans `~/essai-secret`, pour que le nettoyage ne touche rien d'autre.

```
ALP="alpine:3.24.3@sha256:be2656061b536c1883c4034790e21d0a09c5aaaf51968b89368a3c0371ea2c9a"mkdir -p ~/essai-secret && cd ~/essai-secretprintf 'ambre-7731-cobalt' > cle-api.txtchmod 0400 cle-api.txt
```

Le fichier `cle-api.txt` ne contient que la valeur, sans retour à la ligne, et seul son propriétaire peut le lire (`0400`).

Un secret passé par `-e` **reste lisible à trois endroits** : dans `docker inspect`, dans l'environnement du PID 1 et sur le disque de l'hôte. Lancez un conteneur avec le secret en variable, puis exécutez les trois commandes ci-dessous. Elles font apparaître les deux premiers endroits ; le disque vient juste après.

```
docker run -d --name sec-env -e CLE_API=ambre-7731-cobalt "$ALP" sleep 600docker inspect -f '{{json .Config.Env}}' sec-envdocker exec sec-env sh -c 'tr "\0" "\n" < /proc/1/environ | grep CLE_API'docker exec sec-env env | grep CLE_API
```

La première commande doit afficher la liste `Env` avec la ligne `CLE_API=ambre-7731-cobalt` en clair : tout compte qui parle au démon la lit sans entrer dans le conteneur. La deuxième lit `/proc/1/environ`, le fichier où le noyau expose l'environnement du processus 1 ; ses valeurs sont séparées par des octets nuls, d'où le `tr`. La troisième montre que tout processus lancé par `docker exec` reçoit aussi la variable dans son propre environnement.

Retenez que `/proc/1/environ` se lit depuis **tout processus du conteneur qui tourne sous le même utilisateur que le PID 1**, pas seulement depuis l'application : le noyau accorde cette lecture selon l'identité du processus lecteur (voir `man 5 proc_pid_environ`). Un autre utilisateur du conteneur, même root, reçoit `Permission denied`. Docker retire en effet par défaut aux conteneurs la capacité `CAP_SYS_PTRACE` (une capacité est un privilège de root que Docker accorde ou retire séparément), et elle serait nécessaire pour lire l'environnement d'un processus d'un autre utilisateur.

Le troisième endroit est le disque de l'hôte : le démon enregistre la configuration du conteneur, variables comprises, dans `/var/lib/docker/containers/<identifiant>/config.v2.json`. Un secret passé par `-e` est donc aussi **une donnée écrite sur disque**, que toute sauvegarde de `/var/lib/docker` emporte avec elle.

Ce n'est pas un défaut de Docker. Une variable d'environnement sert à configurer : on l'affiche, on l'enregistre, et `docker inspect` doit pouvoir la rendre. Un secret demande l'inverse : une valeur que seule l'application lit, au moment où elle en a besoin.

On le fournit par un **montage bind en lecture seule** : le fichier de l'hôte apparaît dans le conteneur, sa valeur n'entre dans aucune variable, et le démon n'enregistre que son chemin. Lancez un second conteneur avec le même secret, cette fois par le fichier.

```
docker run -d --name sec-fic \  --mount type=bind,source="$PWD/cle-api.txt",target=/run/secrets/cle-api,readonly \  "$ALP" sleep 600docker inspect -f '{{json .Config.Env}}' sec-ficdocker inspect -f '{{json .Mounts}}' sec-fic
```

La première commande doit afficher uniquement `PATH` : plus de `CLE_API`. La seconde affiche le montage avec `"Type":"bind"`, la source sur l'hôte, la destination `/run/secrets/cle-api` et `"RW":false`. Regardez ce que le démon a retenu : un **chemin**, jamais le contenu du fichier. Le dossier `/run/secrets` est la convention de Docker pour ces fichiers, mais rien ne vous y oblige : n'importe quel chemin de destination fonctionne.

Vérifiez maintenant les deux propriétés recherchées : le secret n'est pas dans l'environnement du PID 1, et l'application peut le lire sans pouvoir le modifier.

```
docker exec sec-fic sh -c 'tr "\0" "\n" < /proc/1/environ | grep -c ambre'docker exec sec-fic cat /run/secrets/cle-api; echodocker exec sec-fic sh -c 'echo autre > /run/secrets/cle-api'
```

La première commande doit afficher `0` (aucune ligne ne contient la valeur, même si `grep` rend alors un code de sortie non nul). La deuxième affiche la valeur : le conteneur lit son secret, c'est le but. La troisième échoue avec `Read-only file system` : l'option `readonly` **interdit de réécrire le fichier source de l'hôte**, y compris à un attaquant qui contrôle l'application.

Parce que `--mount` **refuse une source absente**, alors que `-v` la crée. Avec `-v ~/essai-secret/absent.txt:/x:ro`, Docker crée un **répertoire** de ce nom sur l'hôte (en root) et démarre quand même le conteneur : le secret n'existe pas, et personne ne vous le dit. Avec `--mount`, le démon refuse de créer le conteneur, avec un message qui commence par `invalid mount config for type "bind": bind source path does not exist`, suivi du chemin, et le code de retour est 125. Un échec franc vaut mieux qu'un conteneur qui démarre sans son secret.

Le fichier garde les droits qu'il a sur l'hôte, et **un utilisateur du conteneur qui n'est pas son propriétaire ne peut pas le lire**. Essayez avec un identifiant numérique d'utilisateur (uid) quelconque, ici 1234 :

```
docker exec --user 1234 sec-fic cat /run/secrets/cle-api
```

La commande échoue avec `Permission denied` : le fichier est en `0400` et appartient à un autre uid que 1234. Root, lui, lit le fichier sans en être le propriétaire, grâce à la capability `DAC_OVERRIDE` que Docker donne par défaut : dans un conteneur lancé avec `--cap-drop ALL`, root est refusé à son tour. Deux corrections sont propres. Vous pouvez donner le fichier à l'uid de l'application (`sudo chown 1234 cle-api.txt`), ou lancer le conteneur avec `--user` sur l'uid propriétaire. Évitez `chmod 0444`, qui **rend le secret lisible par tous les comptes de l'hôte**. La leçon [Droits sur un volume](https://www.stephane-robert.info/docs/conteneurs/moteurs-conteneurs/docker/droits-sur-un-volume/) détaille ce cas pour les volumes.

Une image qui suit la convention `_FILE` **lit la valeur dans le fichier que vous désignez**, au lieu de la lire dans une variable. L'image officielle de [PostgreSQL](https://www.stephane-robert.info/docs/services/bdd/relationnelles/postgresql/), par exemple, accepte `POSTGRES_PASSWORD_FILE` à la place de `POSTGRES_PASSWORD` : la variable ne contient plus qu'un chemin, et le script de démarrage de l'image lit le contenu du fichier. Essayez avec le mot de passe fictif d'une base jetable.

```
printf 'lagune-5520-quartz' > mdp-base.txt && chmod 0400 mdp-base.txtPG="postgres:18@sha256:3a4264520e121176619f54ff867d12774bc81e95e7b84db58d63bccdb6144b81"docker run -d --name sec-pg \  --mount type=bind,source="$PWD/mdp-base.txt",target=/run/secrets/mdp-base,readonly \  -e POSTGRES_PASSWORD_FILE=/run/secrets/mdp-base "$PG"sleep 8docker logs sec-pg 2>&1 | tail -1docker inspect -f '{{json .Config.Env}}' sec-pg
```

Le journal doit se terminer par `database system is ready to accept connections`, et `Env` doit montrer `POSTGRES_PASSWORD_FILE=/run/secrets/mdp-base` sans la valeur `lagune-5520-quartz`. Sur un répertoire de données vide, cette image refuse de démarrer sans mot de passe, à moins de poser `POSTGRES_HOST_AUTH_METHOD=trust`, que cette leçon n'utilise pas : le démarrage réussi prouve donc que le fichier a été lu.

`Env` ne dit pourtant que ce que le démon a enregistré : il faut encore savoir si le **processus serveur** porte la valeur. Le script de démarrage de cette image l'exporte le temps d'initialiser la base, puis exécute `unset "${!POSTGRES_@}"` juste avant de lancer PostgreSQL. Vérifiez-le dans l'environnement du PID 1, lu par son propre utilisateur :

```
docker exec -u postgres sec-pg sh -c 'tr "\0" "\n" </proc/1/environ | grep -c lagune-5520-quartz'
```

La commande doit afficher `0` : la valeur est absente de la configuration du démon **et** de l'environnement du serveur. Cette seconde propriété vient du script de cette image, pas de la convention elle-même : un script qui exporte la valeur sans la retirer la laisse dans `/proc/1/environ`.

Cette convention **appartient à chaque image, pas à Docker**. Les images officielles de PostgreSQL, de [MySQL](https://www.stephane-robert.info/docs/services/bdd/relationnelles/mysql/) et de [MariaDB](https://www.stephane-robert.info/docs/services/bdd/relationnelles/mysql/) l'appliquent à leurs variables de mot de passe, d'autres images ne la connaissent pas, et Alpine ou [nginx](https://www.stephane-robert.info/docs/services/web/nginx/) ne lisent aucun fichier de leur propre chef. Même pour PostgreSQL, la page [Docker Hub](https://www.stephane-robert.info/docs/conteneurs/registres/docker-hub/) limite la convention à quatre variables : `POSTGRES_PASSWORD`, `POSTGRES_USER`, `POSTGRES_DB` et `POSTGRES_INITDB_ARGS`. Pour savoir si une image la suit, lisez la section de ses variables dans sa page Docker Hub : la liste des variables `_FILE` y figure. Quand l'image ne la supporte pas, il reste deux voies : un script de démarrage qui lit le fichier et lance l'application, ou l'application elle-même configurée pour lire un fichier.

Un secret Compose de type `file` est un **montage bind en lecture seule**, rangé sous `/run/secrets/<nom>` : Compose fait pour vous ce que vous venez d'écrire avec `--mount`. Le bloc racine `secrets:` dit d'où vient la valeur, et la clé `secrets:` du service dit qui y a droit. Enregistrez le fichier ci-dessous sous le nom `compose.yaml` dans `~/essai-secret`, à côté de `cle-api.txt`.

```
services:  api:    image: alpine:3.24.3@sha256:be2656061b536c1883c4034790e21d0a09c5aaaf51968b89368a3c0371ea2c9a    command: ["sleep", "600"]    secrets:      - cle-apisecrets:  cle-api:    file: ./cle-api.txt
```

Une fois le conteneur démarré par `docker compose up -d`, lancez `docker inspect` sur son identifiant (`docker compose ps -q api` le donne) : vous obtenez le même résultat qu'avec `--mount`. `Env` ne porte pas le secret, et un montage `"Type":"bind"` avec `"RW":false` mène vers `/run/secrets/cle-api`. Un secret Compose de type `file` n'est donc **pas chiffré ni stocké ailleurs** : c'est le fichier de l'hôte, avec ses droits, vu en lecture seule. Les droits dans le conteneur sont ceux de la source, et le piège du `Permission denied` de la section précédente s'applique tel quel.

Le bloc racine accepte aussi une valeur lue dans une variable d'environnement de l'hôte (`environment:`), et la forme longue d'un secret attribué à un service. La page [Injecter les secrets, et connaître leurs limites](https://www.stephane-robert.info/docs/conteneurs/orchestrateurs/docker-compose/secrets/) les mesure et détaille le remplacement d'un secret ; cette leçon s'arrête au mécanisme commun, le fichier monté.

Un fichier monté en lecture seule retire le secret de l'environnement et de la configuration du conteneur, mais il n'empêche pas les lecteurs que le conteneur ou l'hôte autorisent déjà. Le tableau dit, pour chaque lecteur, ce qui change par rapport à `-e`.

|Lecteur|Avec `-e`|Avec un fichier monté|
|---|---|---|
|`docker inspect` (tout compte du groupe `docker`)|lit la valeur|ne voit que le chemin du fichier|
|Un processus du conteneur de même utilisateur que le PID 1, par `/proc/1/environ`|lit la valeur|ne trouve rien|
|Un processus du conteneur qui lit le fichier|sans objet|lit la valeur|
|Un compte du groupe `docker` qui lance un autre conteneur avec le même montage|lit la valeur|lit la valeur|
|Root sur l'hôte|lit la valeur|lit la valeur|
|Une sauvegarde de `/var/lib/docker`|contient la valeur|ne contient pas la valeur|

Lisez les lignes qui ne changent pas. Le fichier reste en clair sur le disque de l'hôte, et un compte du groupe `docker` **équivaut à root sur cet hôte** : il peut monter ce même fichier dans un autre conteneur. Un secret monté protège donc contre les fuites par la configuration et par l'environnement, mais **pas contre un hôte compromis**. Garder une valeur chiffrée au repos, la distribuer à plusieurs machines ou la renouveler automatiquement demande un gestionnaire de secrets ou un orchestrateur ; la page [Docker Swarm](https://www.stephane-robert.info/docs/conteneurs/orchestrateurs/docker-swarm/) présente les secrets de cet orchestrateur.

Une dernière fuite ne dépend d'aucune méthode : si l'application écrit sa valeur dans ses journaux, elle sort par `docker logs`, que le secret soit arrivé par fichier ou par variable.

Cette leçon traite le secret au moment de l'exécution. Un secret nécessaire à la construction de l'image ne passe jamais par `ARG` ni par `ENV`, dont les **valeurs restent lisibles dans l'image** (`docker history --no-trunc`). Le montage `RUN --mount=type=secret` de BuildKit le fournit à une seule instruction sans l'écrire dans une couche, à condition que la commande ne le recopie ni ne l'affiche : la leçon [BuildKit : secrets de build et accès privé](https://www.stephane-robert.info/docs/conteneurs/images-conteneurs/build/buildkit/) mesure ces deux fuites.

Partez du symptôme que vous observez, puis lisez ce que le démon et l'hôte savent. Le tableau donne les cinq cas rencontrés dans cette leçon, avec la vérification et la correction de chacun.

|Symptôme|Cause probable|Vérification et correction|
|---|---|---|
|`invalid mount config for type "bind": bind source path does not exist`|Le fichier source n'existe pas (avec `--mount`)|`ls -l` sur le chemin d'hôte, puis créer le fichier|
|Un répertoire du nom du secret apparaît sur l'hôte, l'application ne trouve pas sa valeur|Montage avec `-v` d'une source absente|`ls -ld` sur la source ; supprimer le répertoire, créer le fichier, passer à `--mount`|
|`Permission denied` en lisant `/run/secrets/...`|L'utilisateur du conteneur n'est pas propriétaire d'un fichier en `0400`, ou root a perdu `DAC_OVERRIDE` (`--cap-drop ALL`)|`docker exec <c> id -u`, puis `ls -l` : ajuster le propriétaire ou l'utilisateur du conteneur|
|`Read-only file system` en écrivant dans le secret|Montage `readonly` (comportement voulu)|Écrire ailleurs ; ne jamais retirer `readonly` pour contourner|
|Le secret figure encore dans `docker inspect`|Une variable `-e` ou un `environment:` Compose le porte aussi|`docker inspect -f '{{json .Config.Env}}'` ; retirer la variable|

Quand rien de tout cela ne correspond, relisez l'ordre : l'image supporte-t-elle la convention `_FILE`, le chemin de la variable est-il bien celui de la destination du montage, et le conteneur a-t-il été **recréé après le changement** (un montage ne se modifie pas sur un conteneur existant) ?

Supprimez **uniquement vos objets** : les conteneurs `sec-*`, le projet Compose de la section précédente et le dossier de travail. Ne lancez pas de nettoyage global (`docker system prune`), qui toucherait les objets des autres utilisateurs d'une machine partagée. Le projet Compose se retire depuis `~/essai-secret`, avant la suppression du dossier ; son conteneur ne porte pas le préfixe `sec-`.

```
docker compose downdocker rm -fv sec-env sec-fic sec-pgcd ~ && rm -rf ~/essai-secretdocker ps -a --format '{{.Names}}' | grep -c '^sec-'
```

Le conteneur PostgreSQL crée un volume anonyme pour ses données : l'option `-v` de `docker rm` le supprime avec lui. La dernière commande doit afficher `0`. Le fichier de test ne contient qu'une valeur fictive, mais l'habitude se prend ici : un vrai secret se supprime de son dossier de travail à la fin.

Dans le lab, un jeton aléatoire jetable est gardé dans un dossier privé de l'hôte, et un service Compose doit pouvoir le lire. La commande de ce service n'écrit qu'une empreinte du jeton, et seulement quand elle réussit à le lire. Vous devez rendre le jeton lisible dans le conteneur **sans qu'il apparaisse** dans l'environnement, dans la configuration, dans les journaux, dans l'image ni dans un fichier du projet.

La validation lit le montage du service (type, source privée, lecture seule), puis cherche la valeur du jeton dans la configuration, les journaux, l'image et les fichiers du projet. Elle vérifie ensuite que l'application a bien relu le secret, grâce à l'empreinte qu'elle écrit, et exige qu'une écriture réelle depuis le conteneur soit refusée sans modifier la source. Elle ne contrôle ni la convention `_FILE` ni les droits d'un utilisateur non root : ces deux points **se pratiquent avec la leçon**, pas avec le lab.

- Un secret passé par `-e` est lisible dans `docker inspect`, dans `/proc/1/environ` pour les processus du conteneur de même utilisateur que le PID 1, et dans les fichiers du démon sur l'hôte.
- Un fichier monté avec `--mount type=bind,...,readonly` ne laisse dans la configuration que son chemin : vérifiez-le avec `docker inspect -f '{{json .Config.Env}}'` puis `{{json .Mounts}}`.
- Préférez `--mount` à `-v` : une source absente fait échouer `--mount`, alors que `-v` crée un répertoire à sa place.
- Un utilisateur qui n'est pas propriétaire d'un fichier en `0400` reçoit `Permission denied` : ajustez le propriétaire ou l'utilisateur du conteneur, jamais `0444`.
- La convention `_FILE` (`POSTGRES_PASSWORD_FILE`) est une propriété de l'image, pas de Docker : elle ne vaut que si la page de l'image la liste, et c'est le script de l'image qui décide si la valeur reste dans l'environnement du serveur.
- Un secret Compose de type `file` est ce même montage bind en lecture seule sous `/run/secrets/<nom>`, avec les droits du fichier source.
- Sur un hôte unique, le fichier reste en clair sur le disque et lisible par root et par le groupe `docker` : le montage ferme les fuites par l'environnement, pas la compromission de l'hôte.
- Un secret de build ne passe ni par `ARG` ni par `ENV` : voir BuildKit.

Vérifiez que l'essentiel de cette leçon est acquis. Les questions portent sur le geste et son raisonnement, avec des cas à prédire et à diagnostiquer.

Validez vos connaissances avec ce quiz interactif

#### Informations

- Le chronomètre démarre au clic sur _Démarrer_
- Questions à choix multiples, vrai/faux et réponses courtes
- Vous pouvez naviguer entre les questions
- Les résultats détaillés sont affichés à la fin

Lance le quiz et démarre le chronomètre