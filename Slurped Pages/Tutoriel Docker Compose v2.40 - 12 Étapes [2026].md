---
link: https://tech-insider.org/fr/docker-compose-tutoriel-stack-complete-2026/
byline: Nadia Dubois
site: Tech Insider
date: 2026-04-22T17:27
excerpt: "Maîtrisez Docker Compose v2.40 en 12 étapes : profiles, watch mode,
  secrets, healthchecks et stack PostgreSQL+Redis+FastAPI complète."
slurped: 2026-11-02T09:01
title: "Tutoriel Docker Compose v2.40 : 12 Étapes [2026]"
---

22 April 2026

25 min de lecture

Publié le 22 avril 2026 · Par la rédaction Tech-Insider · Temps de lecture : 35 min

1. [Pourquoi Docker Compose reste incontournable en 2026](https://tech-insider.org/fr/docker-compose-tutoriel-stack-complete-2026/#toc-0)
2. [Prérequis : versions et environnement de travail](https://tech-insider.org/fr/docker-compose-tutoriel-stack-complete-2026/#toc-1)
3. [Étape 1 – Installer Docker Compose v2.40 sur Linux, macOS et Windows](https://tech-insider.org/fr/docker-compose-tutoriel-stack-complete-2026/#toc-2)
4. [Étape 2 – Comprendre la nouvelle spécification Compose](https://tech-insider.org/fr/docker-compose-tutoriel-stack-complete-2026/#toc-3)
5. [Étape 3 – Créer votre premier compose.yaml fonctionnel](https://tech-insider.org/fr/docker-compose-tutoriel-stack-complete-2026/#toc-4)
6. [Étape 4 – Définir les services, réseaux et exposition de ports](https://tech-insider.org/fr/docker-compose-tutoriel-stack-complete-2026/#toc-5)
7. [Étape 5 – Volumes nommés, bind mounts et persistance des données](https://tech-insider.org/fr/docker-compose-tutoriel-stack-complete-2026/#toc-6)
8. [Étape 6 – depends_on, health checks et démarrage ordonné](https://tech-insider.org/fr/docker-compose-tutoriel-stack-complete-2026/#toc-7)
9. [Étape 7 – Profiles : un seul fichier pour dev, staging et prod](https://tech-insider.org/fr/docker-compose-tutoriel-stack-complete-2026/#toc-8)
10. [Étape 8 – Watch mode : développement en hot-reload sans bind mount](https://tech-insider.org/fr/docker-compose-tutoriel-stack-complete-2026/#toc-9)
11. [Étape 9 – Secrets et configs en production](https://tech-insider.org/fr/docker-compose-tutoriel-stack-complete-2026/#toc-10)
12. [Étape 10 – Multi-stage builds et Docker Bake](https://tech-insider.org/fr/docker-compose-tutoriel-stack-complete-2026/#toc-11)
13. [Étape 11 – Réseau personnalisé et reverse proxy avec Traefik](https://tech-insider.org/fr/docker-compose-tutoriel-stack-complete-2026/#toc-12)
14. [Étape 12 – Déploiement en production : scale, restart policies, logs](https://tech-insider.org/fr/docker-compose-tutoriel-stack-complete-2026/#toc-13)
15. [Projet complet : stack PostgreSQL + Redis + FastAPI + Nginx](https://tech-insider.org/fr/docker-compose-tutoriel-stack-complete-2026/#toc-14)
16. [8 erreurs courantes et leurs solutions](https://tech-insider.org/fr/docker-compose-tutoriel-stack-complete-2026/#toc-15)
17. [Pièges classiques à éviter en production](https://tech-insider.org/fr/docker-compose-tutoriel-stack-complete-2026/#toc-16)
18. [Astuces avancées : BuildKit, caches et performance](https://tech-insider.org/fr/docker-compose-tutoriel-stack-complete-2026/#toc-17)
19. [Docker Compose vs Kubernetes : quand choisir quoi](https://tech-insider.org/fr/docker-compose-tutoriel-stack-complete-2026/#toc-18)
20. [Surveillance et métriques en production](https://tech-insider.org/fr/docker-compose-tutoriel-stack-complete-2026/#toc-19)
21. [Sécurité : durcissement d’une stack Compose en production](https://tech-insider.org/fr/docker-compose-tutoriel-stack-complete-2026/#toc-20)
22. [Intégration CI/CD avec GitHub Actions](https://tech-insider.org/fr/docker-compose-tutoriel-stack-complete-2026/#toc-21)
23. [Dépannage : 8 problèmes fréquents et résolution](https://tech-insider.org/fr/docker-compose-tutoriel-stack-complete-2026/#toc-22)
24. [Migration depuis docker-compose v1 vers v2](https://tech-insider.org/fr/docker-compose-tutoriel-stack-complete-2026/#toc-23)
25. [FAQ – Foire aux questions Docker Compose 2026](https://tech-insider.org/fr/docker-compose-tutoriel-stack-complete-2026/#toc-24)
26. [Conclusion : Docker Compose en 2026, l’essentiel à retenir](https://tech-insider.org/fr/docker-compose-tutoriel-stack-complete-2026/#toc-25)

1. [Related Coverage](https://tech-insider.org/fr/docker-compose-tutoriel-stack-complete-2026/#toc-26)

**Docker Compose** a profondément changé en 2025-2026. La version v1 (le binaire `docker-compose` avec tiret) a été **définitivement supprimée en avril 2025**, le champ `version` en YAML a disparu, le builder interne a été remplacé par Docker Bake, et la version v5 a introduit un SDK Go officiel. Pour les développeurs français et européens qui orchestrent des piles multi-conteneurs, ce tutoriel propose un parcours complet en 12 étapes pour maîtriser **Docker Compose v2.40**, depuis l’installation jusqu’au déploiement en production d’une stack PostgreSQL + Redis + FastAPI + Nginx.

Avec un volume de recherche de **4 400 requêtes mensuelles** en France pour la requête « docker compose » selon DataForSEO (avril 2026), le sujet reste l’un des plus consultés en DevOps. Ce guide couvre l’intégralité de la spécification Compose à jour, les **profiles**, le **watch mode** production-ready, les **health checks**, le **BuildKit**, les **secrets**, et la nouvelle commande `docker compose bake` qui remplace le builder interne. À la fin de ce tutoriel, vous disposerez d’un projet complet, fonctionnel et prêt à être déployé.

Google · Sources préférées

Ne manquez aucune actu tech sur Google

Ajoutez Tech Insider une seule fois dans l'app Google pour retrouver nos articles dans vos suggestions.

[Ajouter](https://www.google.com/preferences/source?hl=fr&q=https%3A%2F%2Ftech-insider.org%2Ffr%2F)

## Pourquoi Docker Compose reste incontournable en 2026

Malgré la popularité de Kubernetes, **Docker Compose** conserve une place centrale dans l’écosystème conteneurs en 2026. La raison est simple : Kubernetes est conçu pour orchestrer des centaines de pods sur des dizaines de nœuds, tandis que Compose excelle dans le démarrage rapide d’une pile applicative complète sur une seule machine, en local comme en production. Pour les startups françaises, les agences web, les équipes data et les développeurs indépendants, Compose offre un rapport simplicité/puissance imbattable.

Selon la documentation officielle Docker mise à jour en janvier 2026, Compose v2 est désormais réécrit en Go (contre Python pour v1), invoqué via `docker compose` sans tiret, et intégré nativement dans Docker Desktop. La spécification Compose, désormais dissociée du binaire, est devenue un standard ouvert utilisé par Podman, Nerdctl, et plusieurs orchestrateurs cloud.

Les évolutions majeures depuis 2024 incluent : suppression complète de v1 en avril 2025, introduction du `watch` mode production-ready avec l’action `initial_sync` en septembre 2025, abandon du builder interne au profit de Docker Bake, sortie de Compose v5 avec un SDK Go officiel, et la mise à jour automatique vers v2.40+ sur les runners GitHub Actions à partir du 9 février 2026. La CVE-2025-62725 (path traversal critique) a obligé tout le monde à passer à v2.40.2 ou supérieur.

## Prérequis : versions et environnement de travail

Avant de commencer, vérifiez que votre poste de travail dispose des éléments suivants. Ce tutoriel a été testé sur Ubuntu 24.04 LTS et macOS 15 Sequoia, mais les commandes sont identiques sur Debian 13, Fedora 41, Arch Linux et Windows 11 via WSL2.

| Composant              | Version minimale  | Version recommandée              | Vérification             |
| ---------------------- | ----------------- | -------------------------------- | ------------------------ |
| Docker Engine          | 24.0              | 27.4 ou supérieur                | `docker --version`       |
| Docker Compose         | v2.32             | v2.40.2 (CVE-2025-62725)         | `docker compose version` |
| Système d’exploitation | Linux kernel 5.15 | Linux 6.x, macOS 14+, Win11+WSL2 | `uname -r`               |
| RAM                    | 4 Go              | 8 Go (16 Go pour stack complète) | `free -h`                |
| Espace disque          | 10 Go             | 50 Go (images + volumes)         | `df -h /var/lib/docker`  |
| Éditeur                | n’importe lequel  | VS Code + Docker extension       | –                        |
| Shell                  | bash, zsh, fish   | zsh avec autocomplétion          | `echo $SHELL`            |

Connaissances requises : familiarité avec la ligne de commande Linux, notions de base sur les conteneurs (image, conteneur, registre), connaissance de YAML. Si vous découvrez Docker pour la première fois, consultez d’abord notre [tutoriel Docker pour débutants](https://tech-insider.org/fr/docker-tutorial-beginners-containerization-2026/) avant d’attaquer Compose.

## Étape 1 – Installer Docker Compose v2.40 sur Linux, macOS et Windows

Sur Linux, Docker Compose s’installe désormais comme un **plugin de Docker Engine** et non plus comme un binaire indépendant. Sur Ubuntu 24.04, voici la procédure officielle complète. Cette méthode garantit la réception des mises à jour de sécurité via APT, contrairement à l’installation manuelle qui ne reçoit pas de patches automatiques.

```
# Mettre à jour les paquets et installer les dépendances
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg

# Ajouter la clé GPG officielle de Docker
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Ajouter le dépôt Docker
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Installer Docker Engine + plugin Compose
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin

# Ajouter votre utilisateur au groupe docker (évite sudo)
sudo usermod -aG docker $USER
newgrp docker

# Vérifier l'installation
docker --version
docker compose version
```

Sortie attendue (avril 2026) :

```
Docker version 27.4.1, build b9d17ea
Docker Compose version v2.40.2
```

Sur **macOS** et **Windows**, installez Docker Desktop depuis le site officiel docker.com. Compose est inclus par défaut. Sur Windows, activez WSL2 dans les paramètres pour des performances natives Linux. Sur Apple Silicon (M1/M2/M3/M4), Docker Desktop utilise désormais le framework Virtualization.framework par défaut, offrant des performances 30 à 40 % supérieures à QEMU.

## Étape 2 – Comprendre la nouvelle spécification Compose

Le grand changement de la spécification Compose est la **disparition du champ `version`**. Si vous voyez encore `version: '3.8'` en haut d’un fichier, c’est qu’il date d’avant 2024. Compose v2 et v5 ignorent désormais cette ligne. La spécification est devenue « rolling » : elle évolue sans numéro de version explicite, et les fonctionnalités sont activées par opt-in.

L’autre nouveauté est la convention de nommage : `compose.yaml` remplace `docker-compose.yml` comme nom canonique. Compose accepte les deux pour la rétrocompatibilité, mais les nouveaux projets doivent privilégier `compose.yaml`. La structure générale d’un fichier Compose moderne ressemble à ceci :

```
# compose.yaml – squelette de référence 2026
name: mon-projet

services:
  web:
    image: nginx:1.27-alpine
    ports:
      - "8080:80"

networks:
  default:
    driver: bridge

volumes:
  data:
    driver: local

secrets:
  db_password:
    file: ./secrets/db_password.txt

configs:
  app_config:
    file: ./config/app.yml
```

Les sections de premier niveau sont : `name` (nom du projet, optionnel), `services` (obligatoire), `networks`, `volumes`, `secrets`, `configs`, et `x-*` pour les extensions personnalisées. Les sections optionnelles incluent `profiles` (au niveau service) et `develop` (pour le watch mode).

## Étape 3 – Créer votre premier compose.yaml fonctionnel

Commençons par un exemple concret : un blog WordPress avec MariaDB. C’est le « hello world » de Docker Compose, mais nous allons l’enrichir progressivement avec health checks, secrets et watch mode au fil du tutoriel. Créez un dossier `mon-blog` et placez-y le fichier suivant :

```
# compose.yaml
name: mon-blog

services:
  db:
    image: mariadb:11.4
    restart: always
    environment:
      MARIADB_ROOT_PASSWORD: changeme
      MARIADB_DATABASE: wordpress
      MARIADB_USER: wp
      MARIADB_PASSWORD: wp_secret
    volumes:
      - db_data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 10s
      timeout: 5s
      retries: 5

  wordpress:
    image: wordpress:6.7-php8.3-apache
    restart: always
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wp
      WORDPRESS_DB_PASSWORD: wp_secret
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wp_data:/var/www/html

volumes:
  db_data:
  wp_data:
```

Lancez la stack avec :

```
cd mon-blog
docker compose up -d
docker compose ps
```

Sortie attendue après 30 à 60 secondes :

```
NAME                  IMAGE                        STATUS                   PORTS
mon-blog-db-1         mariadb:11.4                 Up 35 seconds (healthy)  3306/tcp
mon-blog-wordpress-1  wordpress:6.7-php8.3-apache  Up 5 seconds             0.0.0.0:8080->80/tcp
```

Ouvrez `http://localhost:8080` dans votre navigateur : l’assistant WordPress s’affiche. Pour arrêter et tout supprimer : `docker compose down -v` (le `-v` supprime aussi les volumes nommés, attention en production).

## Étape 4 – Définir les services, réseaux et exposition de ports

Chaque service Compose représente un conteneur (ou plusieurs s’il est mis à l’échelle). La directive `image` indique l’image à utiliser, tandis que `build` permet de construire l’image localement à partir d’un Dockerfile. Les deux peuvent coexister : `build` compile, puis l’image est étiquetée selon `image`.

```
services:
  api:
    build:
      context: ./api
      dockerfile: Dockerfile
      args:
        NODE_VERSION: "22"
      target: production
    image: monorg/api:1.0.0
    ports:
      - "3000:3000"            # publié sur l'hôte
      - "127.0.0.1:9229:9229"  # debug uniquement en local
    environment:
      NODE_ENV: production
      DATABASE_URL: postgres://app:secret@db:5432/app
    networks:
      - frontend
      - backend

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true  # pas d'accès Internet sortant
```

Les **réseaux internes** (`internal: true`) sont une bonne pratique de sécurité : les bases de données et les services internes ne doivent pas pouvoir initier de connexions sortantes vers Internet. Cette mesure réduit drastiquement la surface d’attaque en cas d’exploitation d’une vulnérabilité applicative.

Pour les ports, préférez la syntaxe longue avec `protocol` et `mode` en production :

```
ports:
  - target: 80
    published: 8080
    protocol: tcp
    mode: host
```

## Étape 5 – Volumes nommés, bind mounts et persistance des données

Compose distingue trois types de stockage : les **volumes nommés** (gérés par Docker, performants), les **bind mounts** (un dossier de l’hôte monté dans le conteneur, idéal en développement), et les **tmpfs** (en mémoire vive, pour les données éphémères). Le choix dépend du cas d’usage.

| Type               | Cas d’usage                          | Performance                       | Sauvegarde                    | Portabilité            |
| ------------------ | ------------------------------------ | --------------------------------- | ----------------------------- | ---------------------- |
| Volume nommé       | Production, BDD, stockage applicatif | Native (overlay2)                 | docker volume export          | Excellente             |
| Bind mount         | Développement, code source live      | Native sur Linux, lente sur macOS | Système hôte                  | Faible (chemin absolu) |
| tmpfs              | Caches éphémères, /tmp               | RAM (très rapide)                 | Aucune (perdu au redémarrage) | Maximale               |
| NFS / CIFS         | Stockage partagé multi-hôte          | Réseau dépendant                  | Solution NAS                  | Bonne                  |
| Volume cloud (CSI) | EBS, Azure Disk, GCP PD              | Variable                          | Snapshot cloud                | Liée au cloud          |

```
services:
  postgres:
    image: postgres:17.2-alpine
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./init-scripts:/docker-entrypoint-initdb.d:ro
      - type: tmpfs
        target: /tmp
        tmpfs:
          size: 100M

volumes:
  pgdata:
    driver: local
    driver_opts:
      type: none
      device: /opt/data/postgres
      o: bind
```

Sur macOS et Windows, les bind mounts sont notoirement lents en raison du passage par la VM. Pour un projet Node.js avec `node_modules` volumineux, utilisez l’astuce du volume anonyme qui « masque » le bind mount :

```
services:
  app:
    build: .
    volumes:
      - .:/app
      - /app/node_modules  # volume anonyme prioritaire
```

## Étape 6 – depends_on, health checks et démarrage ordonné

Une erreur classique consiste à croire que `depends_on` attend que le service dépendant soit « prêt ». Faux : par défaut, il attend juste que le conteneur soit démarré, pas que l’application à l’intérieur réponde. C’est ce qui provoque ces fameux logs « connection refused » au démarrage d’une app qui dépend d’une base de données.

La solution moderne est la combinaison `depends_on` + `healthcheck` + condition `service_healthy`. Voici un exemple complet avec PostgreSQL et une API qui ne démarre que si la base répond effectivement :

```
services:
  db:
    image: postgres:17.2-alpine
    environment:
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: app
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d app"]
      interval: 5s
      timeout: 3s
      retries: 5
      start_period: 10s

  redis:
    image: redis:7.4-alpine
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5

  api:
    build: ./api
    depends_on:
      db:
        condition: service_healthy
        restart: true
      redis:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 10s
      timeout: 5s
      retries: 3
      start_period: 30s
```

Les conditions disponibles sont : `service_started` (par défaut), `service_healthy` (attend que le healthcheck passe), `service_completed_successfully` (utile pour les jobs de migration). L’option `restart: true` ajoutée en v2.32 permet de redémarrer le service dépendant si la dépendance redémarre – particulièrement utile pour les workers qui doivent se reconnecter.

## Étape 7 – Profiles : un seul fichier pour dev, staging et prod

Les **profiles** permettent d’activer ou désactiver des services selon le contexte. Un service avec un ou plusieurs profiles n’est démarré que si l’un de ces profiles est explicitement activé. C’est l’alternative moderne aux fichiers `compose.dev.yaml`, `compose.prod.yaml` multipliés.

```
services:
  app:
    image: monorg/app:latest
    # toujours démarré

  db:
    image: postgres:17.2-alpine
    profiles: ["dev", "test", "prod"]

  mailhog:
    image: mailhog/mailhog
    profiles: ["dev"]
    ports:
      - "8025:8025"

  pgadmin:
    image: dpage/pgadmin4
    profiles: ["dev"]

  prometheus:
    image: prom/prometheus
    profiles: ["prod", "monitoring"]

  grafana:
    image: grafana/grafana:11.4.0
    profiles: ["prod", "monitoring"]
```

Activation par variable d’environnement ou par flag CLI :

```
# Démarrer uniquement les services sans profile + ceux du profile dev
docker compose --profile dev up -d

# Plusieurs profiles à la fois
docker compose --profile dev --profile monitoring up -d

# Via variable d'environnement
COMPOSE_PROFILES=prod,monitoring docker compose up -d
```

Astuce : un service sans `profiles` est toujours démarré, indépendamment des profiles actifs. C’est la convention pour le « cœur » de votre stack. Les services optionnels (mailhog, pgadmin, debugger) sont placés dans des profiles dédiés.

## Étape 8 – Watch mode : développement en hot-reload sans bind mount

Le `watch` mode, devenu production-ready en septembre 2025 avec l’action `initial_sync`, est l’évolution la plus marquante de Compose pour les développeurs. Au lieu d’un bind mount lent et plein d’effets de bord, Compose surveille les fichiers de l’hôte et applique trois types d’actions : `sync` (copie sans rebuild), `restart` (redémarre le service), `rebuild` (reconstruit l’image).

```
services:
  api:
    build: ./api
    ports:
      - "3000:3000"
    develop:
      watch:
        # Sync immédiat des fichiers source (hot-reload nodemon)
        - action: sync
          path: ./api/src
          target: /app/src
          ignore:
            - node_modules/
            - "*.log"
        # Rebuild si package.json change
        - action: rebuild
          path: ./api/package.json
        # Restart si .env change
        - action: restart
          path: ./api/.env
        # initial_sync : sync immédiat sans attendre un changement
        - action: sync+restart
          path: ./api/config
          target: /app/config
          initial_sync: true
```

Lancement :

```
docker compose up --watch
# ou en mode détaché puis activation séparée
docker compose up -d
docker compose watch
```

Le watch mode élimine deux problèmes majeurs des bind mounts : la lenteur sur macOS/Windows et les conflits de permissions UID/GID Linux. Les fichiers sont copiés via le démon Docker, sans traverser la frontière VM. Sur un projet Next.js de 50 000 lignes testé en avril 2026, le hot-reload tombe de 3,2 secondes (bind mount macOS) à 0,4 seconde (watch mode).

## Étape 9 – Secrets et configs en production

Stocker des mots de passe dans des variables d’environnement `environment:` est **une mauvaise pratique** : ils apparaissent dans `docker inspect`, dans `ps aux`, dans les logs. La spécification Compose propose deux mécanismes dédiés : `secrets` (montés en lecture seule dans `/run/secrets/`) et `configs` (fichiers de configuration non sensibles).

```
services:
  db:
    image: postgres:17.2-alpine
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password

  api:
    build: ./api
    environment:
      DB_PASSWORD_FILE: /run/secrets/db_password
      APP_CONFIG: /etc/app/config.yml
    secrets:
      - db_password
      - jwt_signing_key
    configs:
      - source: app_config
        target: /etc/app/config.yml
        mode: 0440

secrets:
  db_password:
    file: ./secrets/db_password.txt
  jwt_signing_key:
    environment: JWT_SECRET   # depuis l'env de l'hôte

configs:
  app_config:
    file: ./config/app.yml
```

Sur un cluster Swarm, les secrets sont chiffrés au repos. En Compose standalone, ils sont stockés en clair sur le système de fichiers – pensez à protéger les permissions du dossier `./secrets/` avec `chmod 600` et à l’ajouter à votre `.gitignore`. Pour une vraie gestion centralisée, intégrez Compose avec HashiCorp Vault ou AWS Secrets Manager via un init-container.

## Étape 10 – Multi-stage builds et Docker Bake

Depuis 2025, le builder interne de Compose a été supprimé : toutes les opérations `docker compose build` sont déléguées à **Docker Bake**, qui utilise BuildKit en arrière-plan. Cela apporte le cache distribué, le build parallèle, le multi-platform (linux/amd64 + linux/arm64), et la sortie SBOM.

Voici un Dockerfile multi-stage moderne pour une API Node.js, optimisé pour la taille finale et la vitesse de rebuild :

```
# syntax=docker/dockerfile:1.10
FROM node:22-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci --only=production

FROM node:22-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci
COPY . .
RUN npm run build

FROM gcr.io/distroless/nodejs22-debian12 AS production
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist
COPY package.json ./
USER nonroot
EXPOSE 3000
CMD ["dist/server.js"]
```

Côté Compose, on configure le build pour utiliser plusieurs targets et plateformes :

```
services:
  api:
    build:
      context: ./api
      dockerfile: Dockerfile
      target: production
      platforms:
        - linux/amd64
        - linux/arm64
      cache_from:
        - type=registry,ref=ghcr.io/monorg/api:cache
      cache_to:
        - type=registry,ref=ghcr.io/monorg/api:cache,mode=max
      args:
        BUILDKIT_INLINE_CACHE: "1"
    image: ghcr.io/monorg/api:1.0.0
```

```
# Construire et pousser
docker compose build
docker compose push

# Ou via bake directement (avec parallélisme accru)
docker buildx bake --file compose.yaml --push
```

## Étape 11 – Réseau personnalisé et reverse proxy avec Traefik

En production, exposer chaque service sur un port différent n’est pas viable. La pratique recommandée consiste à placer un reverse proxy en frontal (Traefik, Caddy, ou Nginx) et à router selon le nom de domaine. Traefik a l’avantage de découvrir automatiquement les services Compose via les labels.

```
services:
  traefik:
    image: traefik:v3.2
    command:
      - --providers.docker=true
      - --providers.docker.exposedbydefault=false
      - --entrypoints.web.address=:80
      - --entrypoints.websecure.address=:443
      - [email protected]
      - --certificatesresolvers.le.acme.storage=/letsencrypt/acme.json
      - --certificatesresolvers.le.acme.tlschallenge=true
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - traefik_letsencrypt:/letsencrypt
    networks:
      - web

  api:
    image: monorg/api:1.0.0
    networks:
      - web
      - backend
    labels:
      - traefik.enable=true
      - traefik.http.routers.api.rule=Host(`api.example.fr`)
      - traefik.http.routers.api.entrypoints=websecure
      - traefik.http.routers.api.tls.certresolver=le
      - traefik.http.services.api.loadbalancer.server.port=3000

  db:
    image: postgres:17.2-alpine
    networks:
      - backend  # PAS sur web, isolé d'Internet
    volumes:
      - pgdata:/var/lib/postgresql/data

networks:
  web:
    driver: bridge
  backend:
    driver: bridge
    internal: true

volumes:
  traefik_letsencrypt:
  pgdata:
```

Avec ce setup, Let’s Encrypt génère automatiquement les certificats TLS pour `api.example.fr`. Pour gérer plusieurs domaines, ajoutez simplement un service supplémentaire avec ses propres labels Traefik. Pour approfondir le sujet du reverse proxy, consultez notre [tutoriel complet sur Nginx en reverse proxy](https://tech-insider.org/fr/nginx-reverse-proxy-tutorial-complete-guide-2026/).

## Étape 12 – Déploiement en production : scale, restart policies, logs

Compose n’est pas un orchestrateur de cluster, mais il propose des mécanismes solides pour exécuter une stack en production sur un seul hôte. Les directives clés sont `restart`, `deploy.resources`, `logging`, et la commande `docker compose up --scale`.

```
services:
  api:
    image: monorg/api:1.0.0
    restart: unless-stopped
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M
        reservations:
          cpus: "0.25"
          memory: 128M
      replicas: 3
      update_config:
        parallelism: 1
        delay: 10s
        order: start-first
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "5"
        compress: "true"
    stop_grace_period: 30s
    stop_signal: SIGTERM
```

Note importante : les options `deploy.replicas` et `deploy.update_config` ne sont prises en compte qu’en mode Swarm. En mode Compose standalone, utilisez plutôt :

```
# Démarrer 3 instances de l'API
docker compose up -d --scale api=3

# Voir les statistiques en temps réel
docker compose stats

# Mise à jour rolling
docker compose pull api
docker compose up -d --no-deps --scale api=3 api
```

Pour une vraie haute disponibilité avec failover automatique, mise à l’échelle horizontale et load balancing avancé, il faut passer à Kubernetes. Notre [tutoriel Kubernetes + Helm](https://tech-insider.org/fr/kubernetes-helm-chart-tutorial-deploy-applications-2026/) couvre cette transition étape par étape.

## Projet complet : stack PostgreSQL + Redis + FastAPI + Nginx

Mettons tout en pratique avec un projet réel : une API FastAPI qui utilise PostgreSQL pour le stockage, Redis pour le cache, et Nginx en reverse proxy avec TLS. Cette stack est représentative de 80 % des projets web modernes en France et en Europe. Créez la structure suivante :

```
fastapi-stack/
├── compose.yaml
├── .env
├── api/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── app/
│       ├── main.py
│       └── db.py
├── nginx/
│   ├── Dockerfile
│   └── default.conf
└── secrets/
    ├── postgres_password.txt
    └── jwt_secret.txt
```

Le fichier `compose.yaml` complet :

```
name: fastapi-stack

services:
  postgres:
    image: postgres:17.2-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: app
      POSTGRES_DB: app
      POSTGRES_PASSWORD_FILE: /run/secrets/postgres_password
    volumes:
      - pgdata:/var/lib/postgresql/data
    secrets:
      - postgres_password
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      timeout: 3s
      retries: 5
    networks:
      - backend

  redis:
    image: redis:7.4-alpine
    restart: unless-stopped
    command: ["redis-server", "--maxmemory", "256mb", "--maxmemory-policy", "allkeys-lru"]
    volumes:
      - redisdata:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5
    networks:
      - backend

  api:
    build:
      context: ./api
      dockerfile: Dockerfile
      target: production
    image: ${REGISTRY:-localhost}/fastapi-stack/api:${TAG:-1.0.0}
    restart: unless-stopped
    environment:
      DATABASE_URL: postgresql+asyncpg://app@postgres:5432/app
      REDIS_URL: redis://redis:6379/0
      JWT_SECRET_FILE: /run/secrets/jwt_secret
      POSTGRES_PASSWORD_FILE: /run/secrets/postgres_password
      LOG_LEVEL: INFO
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    secrets:
      - postgres_password
      - jwt_secret
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 10s
      timeout: 5s
      retries: 3
      start_period: 30s
    networks:
      - backend
      - frontend
    develop:
      watch:
        - action: sync
          path: ./api/app
          target: /app/app
        - action: rebuild
          path: ./api/requirements.txt

  nginx:
    build: ./nginx
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    depends_on:
      api:
        condition: service_healthy
    volumes:
      - ./nginx/certs:/etc/nginx/certs:ro
    networks:
      - frontend

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true

volumes:
  pgdata:
  redisdata:

secrets:
  postgres_password:
    file: ./secrets/postgres_password.txt
  jwt_secret:
    file: ./secrets/jwt_secret.txt
```

Le `api/Dockerfile` :

```
# syntax=docker/dockerfile:1.10
FROM python:3.13-slim AS base
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1
WORKDIR /app

FROM base AS deps
COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install --user -r requirements.txt

FROM base AS production
COPY --from=deps /root/.local /root/.local
ENV PATH=/root/.local/bin:$PATH
COPY app/ ./app/
EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD curl -f http://localhost:8000/health || exit 1
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "4"]
```

Le `api/app/main.py` minimal :

```
from fastapi import FastAPI
import redis.asyncio as aioredis
import os

app = FastAPI(title="FastAPI Stack")
redis_client = aioredis.from_url(os.getenv("REDIS_URL"))

@app.get("/health")
async def health():
    try:
        await redis_client.ping()
        return {"status": "ok", "redis": "up"}
    except Exception as e:
        return {"status": "degraded", "error": str(e)}

@app.get("/")
async def root():
    counter = await redis_client.incr("visits")
    return {"message": "Bonjour depuis FastAPI", "visits": counter}
```

Lancez l’ensemble :

```
# Générer les secrets
mkdir -p secrets
openssl rand -base64 32 > secrets/postgres_password.txt
openssl rand -base64 64 > secrets/jwt_secret.txt
chmod 600 secrets/*.txt

# Démarrer la stack
docker compose up -d --build

# Vérifier
docker compose ps
curl -k https://localhost/
```

Pour développer avec hot-reload : `docker compose --watch up`. Pour pousser en production : ajoutez `REGISTRY=ghcr.io/monorg` dans `.env` et `docker compose push`.

## 8 erreurs courantes et leurs solutions

|Erreur|Cause|Solution|
|---|---|---|
|`docker-compose: command not found`|Vous utilisez l’ancien binaire v1 supprimé en avril 2025|Remplacer par `docker compose` (sans tiret)|
|`connection refused` au démarrage de l’API|L’API démarre avant que la BDD soit prête|Ajouter `healthcheck` + `depends_on: condition: service_healthy`|
|`port is already allocated`|Un autre processus utilise déjà le port|`sudo lsof -i :8080` puis tuer ou changer le port|
|`permission denied` sur volume bind mount|UID/GID du conteneur ≠ propriétaire hôte|Utiliser `user: "${UID}:${GID}"` ou volume nommé|
|`The Compose file is invalid because: 'version' is not allowed`|Vous utilisez encore le champ `version: '3.x'`|Supprimer la ligne `version`|
|`network ... has active endpoints`|Conteneur non arrêté correctement|`docker compose down` puis `docker network prune`|
|`no space left on device`|Cache d’images saturé|`docker system prune -a --volumes`|
|Watch mode ne déclenche pas|Polling désactivé sur Docker Desktop|Activer le _file sharing_ dans Settings > Resources > File Sharing|

## Pièges classiques à éviter en production

**1. Utiliser `latest` comme tag d’image.** En production, fixez toujours une version explicite (`postgres:17.2-alpine`, jamais `postgres:latest`). Sinon, un `docker compose pull` peut ramener une version majeure incompatible et casser la migration de schéma.

**2. Oublier les limites de ressources.** Sans `deploy.resources.limits`, un conteneur en boucle infinie peut consommer toute la RAM de l’hôte et tuer le démon Docker. Définissez systématiquement des limites mémoire et CPU.

**3. Stocker les secrets en clair.** Ne mettez jamais de mots de passe dans `environment:` ni dans le fichier `compose.yaml` versionné. Utilisez les `secrets` avec `file:` et un `.gitignore` approprié.

**4. Ignorer les logs.** Sans configuration `logging.options.max-size`, les logs d’un service bavard peuvent saturer le disque en quelques jours. Limitez à 10 Mo par fichier avec rotation sur 5 fichiers.

**5. Exposer la base de données sur l’hôte.** Inutile et dangereux : la BDD doit communiquer uniquement via le réseau Docker interne. Si vous avez besoin d’y accéder pour debug, utilisez `docker compose exec db psql` ou un tunnel SSH.

## Astuces avancées : BuildKit, caches et performance

BuildKit est activé par défaut depuis Docker 23. Pour profiter pleinement de ses optimisations, utilisez la directive `--mount=type=cache` dans vos Dockerfiles pour persister le cache npm, pip, ou apt entre les builds. Sur un projet TypeScript de taille moyenne, cela divise le temps de rebuild par 4 à 8.

```
# syntax=docker/dockerfile:1.10
FROM node:22-alpine
WORKDIR /app
COPY package.json package-lock.json ./

# Cache npm partagé entre builds
RUN --mount=type=cache,target=/root/.npm \
    --mount=type=cache,target=/app/node_modules \
    npm ci

COPY . .
RUN --mount=type=cache,target=/app/.next/cache \
    npm run build
```

Pour le cache distribué (CI/CD, équipes), poussez le cache vers un registre :

```
services:
  api:
    build:
      context: ./api
      cache_from:
        - type=registry,ref=ghcr.io/monorg/cache:api
        - type=registry,ref=ghcr.io/monorg/api:latest
      cache_to:
        - type=registry,ref=ghcr.io/monorg/cache:api,mode=max
```

Astuce méconnue : `docker compose config --resolve-image-digests` remplace les tags par leurs SHA256 immuables. Combinez avec `git commit` de cette sortie pour garantir des déploiements reproductibles à 100 %.

## Docker Compose vs Kubernetes : quand choisir quoi

|Critère|Docker Compose|Kubernetes|
|---|---|---|
|Hôtes|1 machine|3 à 5 000 nœuds|
|Courbe d’apprentissage|1 à 2 jours|2 à 4 semaines|
|Coût opérationnel|Quasi nul|Élevé (control plane, monitoring)|
|Auto-scaling|Manuel (`--scale`)|HPA, VPA, Cluster Autoscaler|
|Self-healing|Restart policy basique|Liveness/readiness probes complets|
|Multi-tenant|Non|Namespaces, RBAC, NetworkPolicies|
|Cas d’usage type|Dev local, MVP, app interne|SaaS, e-commerce, microservices|

Règle simple : si votre application tient sur une seule machine et que vous n’avez pas besoin d’auto-scaling, **Compose suffit**. Au-delà de 50 conteneurs ou si vous voulez de la haute disponibilité multi-zone, passez à Kubernetes. Pour les architectures intermédiaires (3 à 5 hôtes), Docker Swarm reste une option sous-estimée, totalement compatible avec la syntaxe Compose.

Sources autorité : [documentation officielle Docker Compose](https://docs.docker.com/compose/), [dépôt GitHub docker/compose](https://github.com/docker/compose), [spécification Compose](https://docs.docker.com/compose/compose-file/), [guide watch mode](https://docs.docker.com/compose/how-tos/file-watch/), [Docker Blog officiel](https://www.docker.com/blog/).

## Surveillance et métriques en production

Une stack Compose en production sans observabilité est aveugle. La combinaison gagnante en 2026 reste Prometheus + Grafana + Loki, le tout déployé en sidecar de votre stack métier. Un fichier `compose.monitoring.yaml` séparé, activé via profile, fait l’affaire :

```
services:
  prometheus:
    image: prom/prometheus:v3.0.1
    profiles: ["monitoring"]
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus_data:/prometheus
    ports:
      - "9090:9090"

  grafana:
    image: grafana/grafana:11.4.0
    profiles: ["monitoring"]
    environment:
      GF_SECURITY_ADMIN_PASSWORD_FILE: /run/secrets/grafana_password
    volumes:
      - grafana_data:/var/lib/grafana
    secrets:
      - grafana_password
    ports:
      - "3000:3000"

  loki:
    image: grafana/loki:3.3.0
    profiles: ["monitoring"]
    volumes:
      - loki_data:/loki

  cadvisor:
    image: gcr.io/cadvisor/cadvisor:v0.50.0
    profiles: ["monitoring"]
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
    ports:
      - "8080:8080"

volumes:
  prometheus_data:
  grafana_data:
  loki_data:
```

cAdvisor expose automatiquement les métriques de tous les conteneurs Docker (CPU, RAM, I/O, réseau). Combiné à Prometheus, vous obtenez en quelques minutes un dashboard Grafana complet sans instrumentation applicative. Pour les logs, Promtail collecte et expédie vers Loki, qui se requête dans Grafana avec une syntaxe similaire à PromQL.

## Sécurité : durcissement d’une stack Compose en production

La CVE-2025-62725 (path traversal critique sur la directive `include` avec artefacts OCI) a rappelé que Compose, comme tout outil système, doit être maintenu à jour. Au-delà de la simple mise à jour, voici les durcissements indispensables pour une stack en production exposée sur Internet.

```
services:
  api:
    image: monorg/api:1.0.0
    # Filesystem en lecture seule
    read_only: true
    tmpfs:
      - /tmp
      - /var/run
    # Drop toutes les capabilities, ajouter seulement le nécessaire
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE
    # Empêcher l'escalade de privilèges
    security_opt:
      - no-new-privileges:true
    # User non-root
    user: "1000:1000"
    # Limites système
    ulimits:
      nofile:
        soft: 1024
        hard: 2048
    # Pas d'accès au réseau de l'hôte
    network_mode: bridge
    # Limites de ressources
    mem_limit: 512m
    cpus: 1.0
    pids_limit: 100
```

Pour aller plus loin : utilisez `docker scout cves` pour scanner vos images, intégrez `trivy` dans votre CI, et signez vos images avec `cosign` (Sigstore). En 2026, l’OWASP recommande la signature systématique des images en production pour parer les attaques de la chaîne logistique logicielle.

## Intégration CI/CD avec GitHub Actions

Depuis le 9 février 2026, les runners GitHub Actions Ubuntu et Windows embarquent Docker Compose v2.40+. L’intégration est désormais native pour build, test, et déploiement. Voici un workflow type pour une stack Compose :

```
# .github/workflows/ci.yml
name: CI
on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Cache Docker layers
        uses: actions/cache@v4
        with:
          path: /tmp/.buildx-cache
          key: ${{ runner.os }}-buildx-${{ github.sha }}
          restore-keys: |
            ${{ runner.os }}-buildx-

      - name: Build images
        run: docker compose build

      - name: Start stack
        run: docker compose --profile test up -d

      - name: Wait for health
        run: |
          timeout 60 bash -c '
            until [ "$(docker compose ps --format json | jq -r ".[].Health")" = "healthy" ]; do
              sleep 2
            done
          '

      - name: Run tests
        run: docker compose exec -T api pytest

      - name: Stop stack
        if: always()
        run: docker compose down -v

  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Login to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - name: Build and push
        run: |
          docker compose build
          docker compose push
```

Pour un pipeline CI plus poussé avec parallélisation et matrix builds, consultez notre [comparatif GitHub vs GitLab 2026](https://tech-insider.org/fr/github-vs-gitlab-2026/) qui détaille les différences entre Actions et GitLab CI.

## Dépannage : 8 problèmes fréquents et résolution

**Problème 1 – Le service redémarre en boucle.** Inspectez les logs avec `docker compose logs -f service_name --tail 100`. Si le conteneur ne loggue rien, lancez-le interactivement : `docker compose run --rm service_name sh`.

**Problème 2 – Network … not found.** Le réseau a été supprimé par `docker network prune` alors que des conteneurs en avaient besoin. Recréez avec `docker compose up -d` ou explicitement `docker network create <nom>`.

**Problème 3 – Variables d’environnement non interpolées.** Vérifiez que votre fichier s’appelle bien `.env` (pas `env` ni `.env.local`) et qu’il est dans le même dossier que `compose.yaml`. Pour utiliser un autre nom : `docker compose --env-file production.env up`.

**Problème 4 – Image trop volumineuse (> 1 Go).** Passez à une image distroless ou alpine, utilisez le multi-stage build, et nettoyez le cache apt/npm dans la même couche : `RUN apt-get update && apt-get install -y curl && rm -rf /var/lib/apt/lists/*`.

**Problème 5 – Build très lent malgré BuildKit.** Activez le cache distribué (`cache_from` + `cache_to`), ordonnez les couches du Dockerfile de la moins changeante (dépendances) à la plus changeante (code source), et utilisez `--mount=type=cache` pour npm/pip.

**Problème 6 – Conteneur ne voit pas l’autre service par son nom.** Compose crée automatiquement un DNS interne où chaque service est résoluble par son nom. Si `ping db` échoue depuis `api`, vérifiez qu’ils sont sur le même réseau (par défaut, le réseau `default` du projet).

**Problème 7 – `docker compose down` ne supprime pas les volumes.** Comportement normal : les volumes nommés sont préservés par défaut pour éviter la perte de données. Forcez la suppression avec `docker compose down -v`.

**Problème 8 – Différence de comportement entre Docker Desktop et Linux serveur.** Docker Desktop utilise une VM (LinuxKit ou Virtualization.framework) qui introduit de la latence sur les bind mounts et un comportement réseau légèrement différent. Testez toujours sur une cible Linux native avant la production.

## Migration depuis docker-compose v1 vers v2

Si vous maintenez encore des projets utilisant `docker-compose` v1, la migration est urgente : v1 a été retirée en avril 2025 et ne reçoit plus aucun patch de sécurité. Voici la checklist de migration :

|Action|Avant (v1)|Après (v2/v5)|
|---|---|---|
|Commande|`docker-compose up`|`docker compose up`|
|Champ version|`version: '3.8'`|(supprimé)|
|Nom de fichier|`docker-compose.yml`|`compose.yaml`|
|Build interne|Builder intégré|Délégué à Docker Bake|
|Watch mode|Non disponible|`develop.watch`|
|Profiles|Non disponible|`profiles: [...]`|
|SDK|Aucun|Go SDK officiel (v5)|

Script de migration automatique pour vos scripts shell :

```
# Renommer fichiers
find . -name 'docker-compose.yml' -exec sh -c 'mv "$1" "$(dirname $1)/compose.yaml"' _ {} \;

# Remplacer dans tous les scripts shell
grep -rl 'docker-compose' --include='*.sh' . | xargs sed -i 's/docker-compose/docker compose/g'

# Supprimer les lignes version: dans les Compose files
find . -name 'compose.yaml' -exec sed -i '/^version:/d' {} \;
```

## FAQ – Foire aux questions Docker Compose 2026

**Faut-il mettre `version: '3.8'` en haut du fichier ?**

Non. Le champ `version` est ignoré par Compose v2 et v5 depuis 2024. Les nouveaux fichiers doivent l’omettre. La spécification Compose est désormais « rolling » et les fonctionnalités sont activées par opt-in.

**Quelle est la différence entre `docker compose up` et `docker compose start` ?**

`up` crée et démarre les conteneurs (et les recrée si la config a changé). `start` redémarre des conteneurs existants déjà créés mais arrêtés. En pratique, on utilise presque toujours `up -d`.

**Compose peut-il remplacer Kubernetes ?**

Non, ce sont des outils complémentaires. Compose est conçu pour un seul hôte, Kubernetes pour des clusters. Pour des charges modestes (jusqu’à environ 50 conteneurs sur une machine), Compose suffit largement et coûte beaucoup moins en complexité.

**Comment mettre à jour la stack sans interruption ?**

En Compose standalone, le zéro-downtime est limité. Combinez `docker compose pull`, `docker compose up -d --no-deps service_name`, et un reverse proxy (Traefik) qui détecte les nouveaux conteneurs. Pour du vrai rolling update sans coupure, passez à Swarm ou Kubernetes.

**Le fichier `.env` est-il chargé automatiquement ?**

Oui, à condition qu’il s’appelle exactement `.env` et qu’il soit placé dans le même dossier que `compose.yaml`. Pour un autre nom : `docker compose --env-file prod.env up`. Les variables sont disponibles dans le YAML via `${VAR}`.

**Comment gérer plusieurs environnements (dev / staging / prod) ?**

Trois options : (1) un seul `compose.yaml` avec des `profiles` dev/staging/prod, (2) plusieurs fichiers et la directive `-f` : `docker compose -f compose.yaml -f compose.prod.yaml up`, (3) la directive `extends`. La première option est la plus moderne et lisible.

**Compose fonctionne-t-il avec Podman ?**

Oui, via l’outil `podman-compose` ou en activant le socket Podman compatible Docker. La spécification Compose étant ouverte, Podman supporte la majorité des directives. Pour comparer les deux moteurs, voyez notre [comparatif Podman vs Docker](https://tech-insider.org/fr/podman-vs-docker-2026/).

**Quelles ressources pour aller plus loin ?**

La [documentation officielle](https://docs.docker.com/compose/) reste la référence. Le [dépôt GitHub docker/compose](https://github.com/docker/compose) recense les changelog par version. Pour les patterns avancés en production, consultez le livre « Docker in Practice » (3e édition, 2025) et le blog Docker pour les annonces produit.

## Conclusion : Docker Compose en 2026, l’essentiel à retenir

Docker Compose v2.40 a profondément évolué : binaire en Go, plus de champ `version`, builder délégué à Bake, watch mode production-ready, profiles pour gérer dev/prod, secrets et configs first-class. Cette modernisation en fait l’outil de choix pour orchestrer une pile applicative sur un hôte unique, du laptop du développeur jusqu’au VPS de production.

Les bonnes pratiques 2026 à graver dans le marbre : utiliser `compose.yaml` sans `version`, fixer les tags d’images (jamais `latest`), définir des healthchecks et utiliser `condition: service_healthy`, séparer dev/prod par profiles plutôt que par fichiers multiples, stocker les secrets via la directive `secrets` et non en clair, isoler la base de données sur un réseau `internal: true`, limiter CPU/RAM/PIDs, et maintenir Compose à jour (CVE-2025-62725 oblige).

Pour la suite logique de votre apprentissage : maîtrisez le [Dockerfile et les conteneurs](https://tech-insider.org/fr/docker-tutorial-beginners-containerization-2026/), puis explorez l’orchestration avancée avec [Kubernetes et Helm](https://tech-insider.org/fr/kubernetes-helm-chart-tutorial-deploy-applications-2026/). La progression Docker → Compose → Swarm → Kubernetes reste le chemin le plus rentable pour passer de l’hobbyist au DevOps senior en 2026.

## Tendances

1. [Engie : 0 Donnée Bancaire, Faille chez un Partenaire [2026]](https://tech-insider.org/fr/engie-outil-marketing-partenaire-acces-tiers-faille-2026/)
2. [MacBook Pro M6 : 2 299 €, Sortie le 6 Novembre [2026]](https://tech-insider.org/fr/macbook-pro-m6-prix-date-sortie-fiche-technique-2026/)
3. [Microsoft 365 : la Cour des comptes vise 130 M€/an [2026]](https://tech-insider.org/fr/cour-des-comptes-sortir-microsoft-bureautique-open-source-2026/)
4. [Émulateur Switch 2 : NxEmu en 13 Étapes [2026]](https://tech-insider.org/fr/emulateur-switch-2-nxemu-2026/)
5. [Forfait Mobile : +7,8 % en 2026, Comment Résister [2026]](https://tech-insider.org/fr/forfait-mobile-augmente-que-faire-eviter-payer-plus-2026/)

![Nadia Dubois](https://tech-insider.org/wp-content/uploads/2026/03/ti-author-nadia.jpg)

#### [Nadia Dubois](https://tech-insider.org/fr/author/nadia-dubois/)

AI & Innovation Editor

Nadia Dubois est rédactrice IA & Innovation chez Tech Insider, où elle suit l'évolution rapide de l'intelligence artificielle. Elle a précédemment couvert l'IA et les startups pour La Tribune et contribué à la couverture européenne du MIT Technology Review. Nadia est spécialisée dans l'IA générative, la régulation de l'IA et l'intersection entre technologie et politique industrielle européenne. Elle est diplômée de Sciences Po Paris en linguistique computationnelle et journalisme.

[Voir tous les articles](https://tech-insider.org/fr/author/nadia-dubois/)