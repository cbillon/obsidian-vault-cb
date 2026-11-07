---
link: https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/
byline: Nadia Dubois
site: Tech Insider
date: 2026-10-31T08:36
excerpt: "Tutoriel mitmproxy 12.3 : interceptez et auditez le trafic HTTPS de
  vos applications en 13 étapes, avec addon Python et rapport RGPD."
slurped: 2026-11-03T17:49
title: "mitmproxy : Auditer le HTTPS en 13 Étapes [2026]"
---

31 October 2026

23 min de lecture

Votre application mobile ou votre outil interne envoie-t-il vraiment seulement ce que vous croyez à des serveurs tiers ? Pour le vérifier, il faut ouvrir le tunnel HTTPS, et **mitmproxy** reste l’outil libre le plus direct pour ça. Le projet est toujours très actif : la version 12.3.0 est sortie le 22 octobre 2026, et la page du projet sur [PyPI](https://pypi.org/project/mitmproxy/12.3.1/) liste déjà une 12.3.1 datée du 25 octobre.

1. [Mitmproxy en bref : ce que l’outil intercepte et comment](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-0)

1. [Ce que mitmproxy ne fait pas](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-1)

3. [Cadre légal : auditer sans franchir la ligne](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-2)
4. [Prérequis et versions à vérifier avant de commencer](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-3)
5. [Étapes 1 à 3 : installer, lancer et vérifier mitmproxy](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-4)

1. [Étape 1 : installer mitmproxy avec pipx](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-5)
2. [Étape 2 : premier lancement avec mitmweb](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-6)
3. [Étape 3 : vérifier le proxy avec curl](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-7)

7. [Étapes 4 et 5 : faire confiance au certificat sur le poste et sur Android](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-8)

1. [Étape 4 : installer l’autorité de certification sur le poste](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-9)
2. [Étape 5 : intercepter une application Android que vous développez](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-10)

9. [Étape 6 : choisir le bon mode pour faire passer le trafic](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-11)
10. [Étapes 7 et 8 : lire les flux et filtrer le bruit](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-12)

1. [Étape 7 : lire un flux requête par requête](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-13)
2. [Étape 8 : maîtriser les filtres](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-14)

12. [Étapes 9 et 10 : exporter les preuves et automatiser avec un script Python](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-15)

1. [Étape 9 : enregistrer, rejouer et exporter avec mitmdump](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-16)
2. [Étape 10 : écrire un addon Python](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-17)

14. [Étape 11 : épinglage de certificat, TLS 1.3 et limites à connaître](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-18)
15. [Étapes 12 et 13 : le projet complet, un rapport d’audit des flux sortants](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-19)

1. [Étape 12 : l’addon d’audit](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-20)
2. [Étape 13 : lancer l’audit et générer le rapport](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-21)

17. [Six pièges courants et comment les éviter](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-22)
18. [Dépannage : 10 problèmes fréquents et leurs solutions](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-23)
19. [Astuces avancées pour des audits plus rapides](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-24)
20. [FAQ : mitmproxy et l’audit du trafic HTTPS](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-25)

1. [Mitmproxy est-il légal ?](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-26)
2. [Quelle version choisir en octobre 2026 ?](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-27)
3. [Mitmproxy est-il gratuit ?](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-28)
4. [Pourquoi mon application refuse-t-elle de se connecter via le proxy ?](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-29)
5. [Quelle différence entre mitmproxy et Wireshark ?](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-30)
6. [Peut-on intercepter du trafic iPhone ?](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-31)
7. [Mitmproxy déchiffre-t-il tout le trafic de mon PC ?](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-32)
8. [Que faire du rapport pour le RGPD ?](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/#toc-33)

Un analyseur de paquets classique montre des octets TLS illisibles dès que la connexion est chiffrée. Si vous avez suivi notre [tutoriel Wireshark 4.6](https://tech-insider.org/fr/wireshark-analyser-trafic-reseau-2026/), vous connaissez cette limite : on voit qui parle à qui, jamais ce qui se dit. Mitmproxy comble ce trou en se plaçant volontairement entre le client et le serveur, avec un certificat que vous contrôlez.

Ce guide vous mène de l’installation à un rapport d’audit automatisé, en 13 étapes et environ 60 minutes. Vous apprendrez à intercepter le trafic d’un navigateur, d’un script et d’une application Android que vous développez, à repérer les données personnelles qui fuitent vers des tiers et à produire un fichier de preuves exploitable pour un dossier RGPD. Tout a été rédigé pour la version 12.3 et pour Python en version stable.

Google · Sources préférées

Ne manquez aucune actu tech sur Google

Ajoutez Tech Insider une seule fois dans l'app Google pour retrouver nos articles dans vos suggestions.

[Ajouter](https://www.google.com/preferences/source?hl=fr&q=https%3A%2F%2Ftech-insider.org%2Ffr%2F)

## Mitmproxy en bref : ce que l’outil intercepte et comment

Le sigle MITM signifie _man-in-the-middle_, l’homme du milieu. La documentation officielle décrit le principe ainsi : le proxy se fait passer pour le serveur auprès du client, puis pour le client auprès du serveur, et il décode le trafic des deux côtés au passage. Pour que le client accepte ce jeu de rôles, il doit faire confiance à une autorité de certification (CA) générée localement par mitmproxy. Sans cette confiance, vous obtenez une erreur de certificat, et c’est exactement le comportement voulu.

Le projet tourne en Python et gère HTTP/1, HTTP/2 et WebSockets, avec une couche TLS qui suit l’évolution du protocole, TLS 1.3 compris. Il se décline en trois programmes livrés ensemble. Le tableau ci-dessous résume leurs rôles, parce que le choix du bon binaire change tout pour la suite du tutoriel.

|Programme|Interface|Usage typique|Quand le choisir|
|---|---|---|---|
|`mitmproxy`|Terminal interactif (TUI)|Explorer, filtrer, modifier et rejouer des requêtes au clavier|Session de débogage sur un serveur sans écran|
|`mitmweb`|Interface web locale|Même moteur, avec tableau des flux et panneau de détails|Premier contact, démonstration, audit à plusieurs|
|`mitmdump`|Ligne de commande, sans interface|Enregistrer, rejouer, appliquer des scripts en lot|Automatisation, intégration continue, rapports|

Les trois partagent le même moteur, les mêmes filtres et les mêmes scripts. Ce que vous apprenez sur l’un vaut donc pour les autres. Côté nouveautés récentes, mitmweb a reçu début octobre 2026 des colonnes redimensionnables dans le tableau des flux, et plusieurs vues de contenu se sont ajoutées dans la foulée : NDJSON le 13 octobre, puis YAML, CSV et TSV le 22 octobre, comme le montre le [commit d’ajout de la vue YAML](https://github.com/mitmproxy/mitmproxy/actions/runs/39793798291).

### Ce que mitmproxy ne fait pas

Mitmproxy n’est pas un outil de piratage clé en main. Il ne casse aucun chiffrement et ne contourne rien tout seul. Si l’application vérifie le certificat qu’on lui présente (épinglage de certificat, ou _pinning_), la connexion échoue, et l’étape 11 explique ce que vous pouvez légitimement faire dans ce cas. Il ne remplace pas non plus un scanner de vulnérabilités : il vous montre le trafic, c’est à vous de l’interpréter.

## Cadre légal : auditer sans franchir la ligne

Avant la première commande, une règle simple : n’interceptez que ce qui vous appartient ou ce pour quoi vous avez une autorisation écrite. En France, le Code pénal sanctionne l’accès frauduleux à un système informatique et l’interception de correspondances privées. Installer un certificat racine sur l’appareil d’un tiers sans qu’il le sache entre dans ce cadre. Votre propre téléphone, vos propres applications, un banc de test de l’entreprise avec accord de la direction : là, vous êtes à l’abri.

Le RGPD ajoute un angle utile. Un responsable de traitement doit savoir quelles données quittent ses applications et vers quels sous-traitants. Un audit au proxy produit justement cette cartographie. La CNIL attend des organisations qu’elles maîtrisent les traceurs et les transferts, et un journal de flux daté vaut mieux qu’une déclaration de bonne foi. Gardez toutefois en tête que ce journal contient des données personnelles réelles (les vôtres, en test) : stockez-le chiffré et supprimez-le une fois le rapport rédigé.

- Utilisez des comptes de test, jamais de vrais identifiants de clients.
- Isolez la machine d’audit sur un réseau dédié si l’application cible n’est pas la vôtre.
- Désinstallez le certificat racine mitmproxy dès la fin de la session.
- Notez la date, la version de l’application et celle de mitmproxy dans le rapport.

## Prérequis et versions à vérifier avant de commencer

Le tutoriel fonctionne sous Linux, macOS et Windows 11. Les commandes sont données pour un shell POSIX, avec les équivalents Windows signalés quand ils diffèrent. Comptez 60 minutes, dont une quinzaine pour la partie Android si vous la suivez.

|Élément|Version utilisée|Remarque|
|---|---|---|
|mitmproxy|12.3.0 (22 octobre 2026), 12.3.1 sur PyPI|Prenez la dernière 12.3.x disponible chez vous|
|Python|3.15.2, dernière stable au 26 octobre 2026|Vérifiez sur PyPI les versions de Python déclarées compatibles|
|Python à éviter|3.16.0a1 (alpha), 3.10 (fin de vie le 1er octobre 2026)|Aucune des deux ne convient à un poste d’audit|
|pipx|Version récente|Isole mitmproxy de vos autres projets Python|
|Docker (facultatif)|Moteur récent|Pour l’image officielle `mitmproxy/mitmproxy`|
|Appareil de test|Un téléphone Android ou un émulateur|Pour l’étape 5, sur une application que vous développez|
|jq|Version récente|Pour trier les rapports JSON à l’étape 9|

Un détail d’actualité mérite votre attention. Fin octobre 2026, un incident touchant des autorités de certification eMudhra a poussé la Python Software Foundation à publier en urgence les versions 3.15.1 le 21 octobre, puis 3.15.2, 3.14.10, 3.13.18, 3.12.16 et 3.11.18 le 26 octobre. De son côté, mitmproxy 12.3.0 a retiré les certificats eMudhra de la liste de confiance des binaires précompilés. Si vous gardez un poste d’audit sur une vieille version, mettez-le à jour avant de commencer : c’est précisément le genre de détail qui fausse un audit TLS.

## Étapes 1 à 3 : installer, lancer et vérifier mitmproxy

### Étape 1 : installer mitmproxy avec pipx

La méthode la plus propre consiste à passer par `pipx`, qui installe chaque outil Python dans son propre environnement virtuel. Vous évitez ainsi de mélanger les dépendances de mitmproxy avec celles de vos projets. Sur Debian ou Ubuntu, installez d’abord pipx, puis mitmproxy.

```
sudo apt update && sudo apt install -y pipx jq
pipx ensurepath
exec $SHELL -l

pipx install mitmproxy
mitmproxy --version
```

Sur macOS, `brew install pipx` suit le même principe. Sous Windows 11, le plus simple est de télécharger l’installateur ou l’archive des binaires autonomes sur le site du projet, qui embarquent leur propre Python. Dans tous les cas, la commande de version doit afficher la branche 12.3 ou plus récente. Voici un exemple de sortie (vos numéros de version peuvent différer d’un cran).

```
Mitmproxy: 12.3.1
Python:    3.15.2
OpenSSL:   (version liée à votre système)
Platform:  Linux-x86_64
```

Vous préférez ne rien installer sur le poste ? L’image Docker officielle fait l’affaire, et une couche d’image taguée 12.3 est publiée sur le [Docker Hub](https://hub.docker.com/layers/mitmproxy/mitmproxy/12.3/images/sha256-145dabd32b26e8e2c6651a75c01bfd455831d162f276443a7b181d0ced2a7120). Montez un volume pour conserver l’autorité de certification entre deux lancements, sinon chaque conteneur en fabriquerait une nouvelle et vous devriez réinstaller le certificat à chaque fois.

```
mkdir -p ~/.mitmproxy
docker run --rm -it \
  -p 8080:8080 -p 127.0.0.1:8081:8081 \
  -v ~/.mitmproxy:/home/mitmproxy/.mitmproxy \
  mitmproxy/mitmproxy mitmweb --web-host 0.0.0.0
```

### Étape 2 : premier lancement avec mitmweb

Lancez `mitmweb` dans un terminal. Il démarre le proxy sur le port 8080 et ouvre l’interface web sur le port 8081 de la machine locale. Au premier démarrage, mitmproxy génère son autorité de certification dans le dossier `~/.mitmproxy`.

```
mitmweb --listen-port 8080 --web-port 8081

# Sortie attendue (extrait)
# Proxy server listening at http://*:8080
# Web server listening at http://127.0.0.1:8081/
```

Ouvrez l’adresse affichée dans votre navigateur. Vous voyez un tableau vide : c’est normal, aucun client n’utilise encore le proxy. Si vous préférez le clavier, remplacez `mitmweb` par `mitmproxy` et vous obtenez la même vue dans le terminal.

### Étape 3 : vérifier le proxy avec curl

Avant de toucher au moindre appareil, testez la chaîne complète avec `curl`. Cette vérification isole d’éventuels soucis de configuration réseau de ceux du certificat. Dans un second terminal :

```
curl -sS -o /dev/null -w "%{http_code}\n" \
  -x http://127.0.0.1:8080 \
  --cacert ~/.mitmproxy/mitmproxy-ca-cert.pem \
  https://example.org/
```

La commande doit afficher `200`, et une ligne `GET https://example.org/` apparaît aussitôt dans mitmweb. Cliquez dessus : vous lisez les en-têtes et le corps de la réponse, alors que la connexion était bien chiffrée de bout en bout. Si curl répond par une erreur de certificat, le fichier PEM n’a pas été généré, relancez mitmweb une première fois pour le créer.

## Étapes 4 et 5 : faire confiance au certificat sur le poste et sur Android

### Étape 4 : installer l’autorité de certification sur le poste

Pour auditer un navigateur ou une application de bureau, le système doit reconnaître l’autorité de mitmproxy. Une astuce pratique : configurez le proxy du navigateur sur `127.0.0.1:8080`, puis visitez `http://mitm.it`. Cette page spéciale, servie par mitmproxy lui-même, propose le bon fichier pour chaque plateforme. Vous pouvez aussi passer par la ligne de commande.

```
# Debian / Ubuntu
sudo cp ~/.mitmproxy/mitmproxy-ca-cert.pem /usr/local/share/ca-certificates/mitmproxy.crt
sudo update-ca-certificates

# macOS
sudo security add-trusted-cert -d -r trustRoot \
  -k /Library/Keychains/System.keychain ~/.mitmproxy/mitmproxy-ca-cert.pem

# Windows 11 (PowerShell administrateur)
certutil -addstore -f "ROOT" "$env:USERPROFILE\.mitmproxy\mitmproxy-ca-cert.cer"
```

Firefox garde son propre magasin de certificats. Il faut donc importer le fichier PEM dans ses paramètres de sécurité, section des certificats, onglet des autorités. Pensez à noter l’heure de l’installation : vous la retirerez à la fin de l’audit (voir la liste de contrôle plus bas).

### Étape 5 : intercepter une application Android que vous développez

Sur Android, deux obstacles se cumulent. D’abord, depuis Android 7 (API 24), les applications ne font plus confiance aux certificats ajoutés par l’utilisateur, sauf si elles le déclarent. Ensuite, le téléphone doit passer par le proxy de votre machine. Une conférence du Chaos Communication Camp 2023, [consacrée à la lecture et à la modification du trafic Android avec mitmproxy](https://media.ccc.de/v/camp2023-57313-read_and_manipulate_network_traffic_on_android_with_mitmproxy), détaille ces écueils et reste une bonne ressource complémentaire.

Pour votre propre application, la solution propre est de faire confiance aux certificats utilisateur uniquement dans les variantes de débogage. Ajoutez ce fichier, par exemple `res/xml/network_security_config.xml`, et référencez-le dans le manifeste de la variante debug.

```
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <debug-overrides>
        <trust-anchors>
            <certificates src="https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/user" />
            <certificates src="https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/system" />
        </trust-anchors>
    </debug-overrides>
</network-security-config>
```

Ensuite, sur le téléphone, ouvrez les réglages Wi-Fi, passez le proxy en mode manuel, saisissez l’adresse IP de votre machine et le port 8080. Visitez `http://mitm.it` depuis le navigateur du téléphone, téléchargez le certificat Android et installez-le comme certificat d’autorité (CA) dans les paramètres de sécurité. Lancez enfin votre build de débogage : ses requêtes apparaissent dans mitmweb.

Pour un trafic qui ne passe pas par le proxy du système (certaines bibliothèques l’ignorent), le mode WireGuard de l’étape suivante règle le problème sans toucher aux réglages Wi-Fi.

## Étape 6 : choisir le bon mode pour faire passer le trafic

Par défaut, mitmproxy fonctionne en proxy explicite (mode `regular`) : le client sait qu’il parle à un proxy. Cela suffit pour un navigateur, un script ou un téléphone configuré à la main, mais certaines applications ignorent les réglages de proxy. Mitmproxy propose donc plusieurs modes, qui se choisissent avec l’option `--mode`. Le tableau compare les plus utiles pour un audit.

|Mode|Commande|Principe|Cas d’usage|
|---|---|---|---|
|Explicite (défaut)|`mitmweb`|Le client est configuré pour utiliser le proxy|Navigateur, curl, scripts, téléphone avec proxy Wi-Fi|
|Transparent|`mitmweb --mode transparent`|Le routeur ou le pare-feu redirige le trafic vers le proxy|Passerelle de laboratoire sous Linux|
|WireGuard|`mitmweb --mode wireguard`|Mitmproxy lance un serveur WireGuard, le client s’y connecte|Applications qui ignorent le proxy, mobiles|
|Local|`mitmweb --mode local:nom_de_l_app`|Capture du trafic d’un processus donné sur la même machine|Application de bureau, sans réglage réseau|
|Amont|`mitmweb --mode upstream:http://proxy:3128`|Chaînage derrière un autre proxy|Poste d’entreprise avec proxy obligatoire|

Le mode local dépend de votre système et de la version installée, vérifiez donc l’aide intégrée (`mitmweb --help`) avant de vous y fier. Le mode WireGuard, lui, est le plus polyvalent pour un téléphone : au lancement, la console affiche une configuration à importer dans l’application WireGuard officielle, sous forme de texte et de QR code.

```
mitmweb --mode wireguard --web-port 8081

# Le terminal affiche alors la configuration client WireGuard et un QR code
# Scannez-le avec l'application WireGuard du téléphone, activez le tunnel,
# puis installez le certificat via http://mitm.it comme à l'étape 5.
```

Si des clients extérieurs à la machine (un téléphone, une VM) vous répondent par un refus, c’est souvent à cause de la protection qui limite le proxy aux adresses locales. Vous pouvez la lever pour vos tests avec `--set block_global=false`, mais seulement sur un réseau que vous maîtrisez : un proxy d’interception ouvert sur Internet est une faille en soi.

## Étapes 7 et 8 : lire les flux et filtrer le bruit

### Étape 7 : lire un flux requête par requête

Une fois le trafic dirigé vers le proxy, mitmweb se remplit vite. Chaque ligne est un _flow_ : une requête et sa réponse. Cliquez sur une ligne pour ouvrir ses onglets. L’onglet de requête montre la méthode, l’URL, les en-têtes, les cookies et le corps. Celui de réponse affiche le code, les en-têtes et le contenu décodé : JSON indenté, HTML, image, et désormais YAML, CSV ou TSV grâce aux vues ajoutées en octobre 2026. L’onglet de détails donne l’adresse IP du serveur, la version de TLS négociée et les informations sur le certificat présenté.

Pour un premier audit, ouvrez votre application, faites un parcours complet (inscription, connexion, achat factice, déconnexion) et laissez mitmweb tourner. Regardez trois choses : les domaines contactés, les données dans les corps de requête et les identifiants présents dans les en-têtes. Un domaine inattendu est le signal le plus fréquent d’un SDK tiers qui parle dans votre dos.

Dans la version en terminal, les raccourcis les plus utiles sont `?` pour l’aide, `Entrée` pour ouvrir un flux, `e` pour éditer, `r` pour rejouer une requête, `z` pour vider la liste et `q` pour revenir en arrière. L’interception manuelle (touche `i`) met en pause les flux qui correspondent à un filtre, ce qui permet de modifier une requête avant son envoi puis de la libérer avec `a`.

### Étape 8 : maîtriser les filtres

Les filtres sont la fonction qui fait gagner le plus de temps. Ils s’écrivent dans la barre de recherche de mitmweb ou avec la touche `f` dans le terminal, et se combinent avec `&` (et), `|` (ou) et `!` (non). Le tableau regroupe ceux que vous utiliserez à chaque audit.

|Filtre|Signification|Exemple|
|---|---|---|
|`~d domaine`|Flux dont l’hôte contient le texte|`~d doubleclick`|
|`~u motif`|URL correspondant à une expression régulière|`~u /api/v2/users`|
|`~m POST`|Méthode HTTP|`~m POST & ~d monapp.fr`|
|`~c 4`|Code de réponse (début de code accepté selon le motif)|`~c 401`|
|`~bq texte`|Texte dans le corps de la requête|`~bq email`|
|`~bs texte`|Texte dans le corps de la réponse|`~bs token`|
|`~hq en-tête`|Texte dans les en-têtes de requête|`~hq Authorization`|
|`!~d domaine`|Exclusion d’un domaine|`!~d monapp.fr`|

Un réflexe d’audit consiste à écrire `!~d monapp.fr` pour afficher uniquement ce qui sort du périmètre de votre propre service. Tout ce qui reste est tiers par définition : mesure d’audience, publicité, cartographie, rapports de plantage. Chaque ligne restante mérite une question simple : en avons-nous besoin, et l’utilisateur en a-t-il été informé ?

## Étapes 9 et 10 : exporter les preuves et automatiser avec un script Python

### Étape 9 : enregistrer, rejouer et exporter avec mitmdump

Une session d’audit doit laisser une trace reproductible. Avec `mitmdump`, vous enregistrez tous les flux dans un fichier, que vous pouvez relire plus tard sans refaire le parcours. Vous pouvez aussi exporter une archive HAR, format lisible par les outils de développement des navigateurs.

```
# Enregistrer la session (Ctrl+C pour arrêter)
mitmdump -w audit-2026-10-31.flows --set flow_detail=1

# Relire hors ligne, sans proxy actif
mitmdump -nr audit-2026-10-31.flows "~d google"

# Exporter en HAR pendant la capture
mitmdump --set hardump=./audit.har
```

L’option `-n` évite de démarrer un serveur proxy, et `-r` lit un fichier existant. La sortie d’une relecture ressemble à ceci, avec un résumé par flux.

```
127.0.0.1:52144: GET https://www.google-analytics.com/g/collect?v=2&tid=G-XXXX...
              << 204 No Content 0b
127.0.0.1:52150: POST https://monapp.fr/api/v2/login
              << 200 OK 412b
```

Pour trier un HAR, `jq` suffit. La commande suivante liste les domaines contactés avec leur nombre de requêtes, ce qui donne en quelques secondes la cartographie des destinataires.

```
jq -r '.log.entries[].request.url' audit.har \
  | awk -F/ '{print $3}' | sort | uniq -c | sort -rn | head -20
```

### Étape 10 : écrire un addon Python

La vraie puissance de mitmproxy tient à ses addons, de simples fichiers Python qui réagissent à des événements : une requête part, une réponse arrive, la session se termine. Voici un addon minimal qui signale tout appel vers des domaines de suivi connus et bloque ceux d’une liste noire pendant vos tests.

```
import logging
from mitmproxy import http

SUIVI = ("google-analytics.com", "doubleclick.net", "appsflyer.com", "adjust.com")
BLOQUES = ("doubleclick.net",)


class DetecteurSuivi:
    def request(self, flow: http.HTTPFlow) -> None:
        hote = flow.request.pretty_host
        if hote.endswith(SUIVI):
            logging.warning("Suivi détecté : %s %s", flow.request.method, hote)
        if hote.endswith(BLOQUES):
            flow.response = http.Response.make(
                403, b"Bloqué par l'audit", {"Content-Type": "text/plain"}
            )


addons = [DetecteurSuivi()]
```

Lancez-le avec `mitmdump -s suivi.py`. Chaque appel vers un domaine de la liste produit un avertissement, et les appels bloqués reçoivent une réponse 403 fabriquée par le proxy, sans jamais atteindre le serveur. L’application réagit alors comme si le tiers était injoignable, ce qui révèle si elle plante ou se dégrade proprement quand un tracker disparaît.

Les événements les plus courants sont `request`, `response`, `error`, `load` (au chargement du script) et `done` (à l’arrêt). Les attributs à connaître sont `flow.request.pretty_host`, `flow.request.path`, `flow.request.query`, `flow.request.headers` et `flow.request.get_text(strict=False)` pour lire le corps sans lever d’exception sur un contenu binaire.

## Étape 11 : épinglage de certificat, TLS 1.3 et limites à connaître

Tôt ou tard, une application refusera de parler à votre proxy. La cause la plus fréquente est l’épinglage de certificat : l’application embarque l’empreinte du certificat ou de la clé attendus et rejette tout autre, y compris une autorité installée par l’utilisateur. Banques, messageries et beaucoup d’applications de santé le font, justement pour empêcher ce que vous êtes en train de faire.

Que faire, légitimement ? Sur votre propre application, désactivez l’épinglage dans la variante de débogage, avec le même mécanisme de configuration que celui de l’étape 5. Sur une application tierce, ne cherchez pas à contourner la protection sans autorisation écrite : c’est le périmètre où l’audit bascule dans l’illégal. Notez plutôt dans le rapport que l’application épingle ses certificats, ce qui est en soi un point positif.

Côté protocole, TLS 1.3, défini par la [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446), chiffre davantage d’éléments de la négociation que ses prédécesseurs, ce qui rend l’écoute passive plus difficile et l’interception active, comme celle de mitmproxy, plus visible pour un client attentif. Une correction récente du projet fait d’ailleurs échouer la connexion quand une alerte TLS fatale arrive après la poignée de main, signe que cette couche reste travaillée. Voici les situations où l’interception échoue, avec le diagnostic associé.

- **Épinglage de certificat :** l’application coupe la connexion dès la poignée de main, mitmweb affiche une erreur TLS côté client.
- **Autorité non reconnue :** le certificat n’est pas dans le bon magasin (Firefox, Java, Android API 24 et plus).
- **Trafic hors HTTP :** protocoles propriétaires sur TCP ou UDP que le proxy HTTP ne comprend pas.
- **QUIC et HTTP/3 :** certains clients basculent sur UDP et contournent le proxy, ce qui se règle souvent en bloquant le port 443 en UDP sur la passerelle de test.
- **Authentification mutuelle :** le serveur exige un certificat client que le proxy ne possède pas.

## Étapes 12 et 13 : le projet complet, un rapport d’audit des flux sortants

Il est temps d’assembler le tout. Le projet final tient en trois fichiers : un addon qui observe chaque requête, un script de lancement et un générateur de rapport. Le but est de répondre à une question que se pose tout responsable de traitement : vers quels domaines tiers partent des données qui ressemblent à des données personnelles pendant un parcours utilisateur ? Créez un dossier `audit-flux` et placez-y les trois fichiers.

### Étape 12 : l’addon d’audit

L’addon compte les requêtes par hôte, distingue votre domaine des domaines tiers et cherche dans l’URL, les en-têtes, les cookies et le corps trois familles de motifs : adresses e-mail, identifiants de type UUID (typiques des identifiants publicitaires) et coordonnées GPS précises. À l’arrêt, il écrit un fichier JSON.

```
# audit_rgpd.py
import json
import logging
import os
import re
from collections import defaultdict

from mitmproxy import http

DOMAINE_PROPRE = os.environ.get("AUDIT_DOMAINE", "monapp.fr")
SORTIE = os.environ.get("AUDIT_SORTIE", "audit.json")

MOTIFS = {
    "email": re.compile(r"[\w.+-]+@[\w-]+\.[\w.-]+"),
    "uuid": re.compile(
        r"\b[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}\b", re.I
    ),
    "coordonnees": re.compile(r"-?\d{1,3}\.\d{4,}\s*[,&]\s*-?\d{1,3}\.\d{4,}"),
}


class AuditRGPD:
    def __init__(self):
        self.hotes = defaultdict(
            lambda: {"requetes": 0, "tiers": False, "fuites": set()}
        )

    def request(self, flow: http.HTTPFlow) -> None:
        hote = flow.request.pretty_host
        entree = self.hotes[hote]
        entree["requetes"] += 1
        entree["tiers"] = not hote.endswith(DOMAINE_PROPRE)

        entetes = " ".join(f"{k}={v}" for k, v in flow.request.headers.items())
        corps = flow.request.get_text(strict=False) or ""
        contenu = " ".join([flow.request.pretty_url, entetes, corps])

        for nom, motif in MOTIFS.items():
            if motif.search(contenu):
                entree["fuites"].add(nom)

    def done(self) -> None:
        rapport = [
            {
                "hote": hote,
                "requetes": d["requetes"],
                "tiers": d["tiers"],
                "fuites": sorted(d["fuites"]),
            }
            for hote, d in sorted(self.hotes.items())
        ]
        with open(SORTIE, "w", encoding="utf-8") as f:
            json.dump(rapport, f, ensure_ascii=False, indent=2)
        logging.info("Rapport JSON écrit dans %s", SORTIE)


addons = [AuditRGPD()]
```

### Étape 13 : lancer l’audit et générer le rapport

Le générateur transforme le JSON en tableau Markdown, trié pour que les domaines tiers qui reçoivent des données sensibles apparaissent en premier.

```
# rapport.py
import json
import sys

with open(sys.argv[1], encoding="utf-8") as f:
    lignes = json.load(f)

lignes.sort(key=lambda d: (not d["tiers"], -len(d["fuites"]), -d["requetes"]))

print("# Rapport d'audit des flux sortants\n")
print("| Hôte | Requêtes | Tiers | Données repérées |")
print("|---|---|---|---|")
for d in lignes:
    tiers = "oui" if d["tiers"] else "non"
    fuites = ", ".join(d["fuites"]) or "aucune"
    print(f"| {d['hote']} | {d['requetes']} | {tiers} | {fuites} |")
```

Reste le script de lancement, qui enchaîne capture, enregistrement des flux bruts et rapport. Le `|| true` évite que l’interruption au clavier n’arrête le script avant la génération du rapport.

```
#!/usr/bin/env bash
# run_audit.sh
set -euo pipefail

export AUDIT_DOMAINE="${1:-monapp.fr}"
JOUR="$(date +%F)"
export AUDIT_SORTIE="audit-${JOUR}.json"

echo "Proxy actif sur le port 8080. Faites votre parcours, puis Ctrl+C."
mitmdump -s audit_rgpd.py -w "flux-${JOUR}.flows" --set flow_detail=0 || true

python3 rapport.py "$AUDIT_SORTIE" > "rapport-${JOUR}.md"
echo "Rapport : rapport-${JOUR}.md"
```

```
chmod +x run_audit.sh
./run_audit.sh monapp.fr
```

Après un parcours d’inscription avec un compte de test, le rapport ressemble à l’exemple ci-dessous. Les valeurs sont illustratives, les vôtres dépendront de l’application.

```
# Rapport d'audit des flux sortants

| Hôte | Requêtes | Tiers | Données repérées |
|---|---|---|---|
| analytics.exemple-tiers.com | 14 | oui | email, uuid |
| pub.exemple-regie.net | 9 | oui | uuid, coordonnees |
| cdn.exemple-tiers.com | 31 | oui | aucune |
| api.monapp.fr | 58 | non | email |
```

Lecture du résultat : l’adresse e-mail du compte de test part vers un outil d’analyse tiers, et une régie publicitaire reçoit un identifiant et une position précise. Chacune de ces deux lignes devient une question pour le délégué à la protection des données : base légale, consentement recueilli avant l’envoi, contrat de sous-traitance. Le CDN, lui, ne reçoit rien de sensible, et la ligne de votre propre API est normale.

Un dernier conseil de méthode. Répétez l’audit deux fois : une fois en refusant les traceurs dans la fenêtre de consentement, une fois en les acceptant. La différence entre les deux rapports est la preuve la plus parlante que le refus est (ou n’est pas) respecté.

## Six pièges courants et comment les éviter

1. **Oublier de retirer le certificat racine.** Une autorité mitmproxy laissée dans le magasin de confiance permet à quiconque obtient le fichier de clé privée d’usurper n’importe quel site pour vous. Retirez-la dès l’audit terminé, et supprimez le dossier `~/.mitmproxy` si la machine est partagée.
2. **Ouvrir le proxy sur un réseau non maîtrisé.** Avec `block_global=false` sur un Wi-Fi public, n’importe qui peut relayer son trafic par votre machine. Limitez l’écoute à une interface de laboratoire.
3. **Croire que Firefox lit le magasin du système.** Il garde le sien. Si seul Firefox échoue, importez le certificat dans ses paramètres.
4. **Laisser traîner les fichiers de flux.** Un fichier `.flows` contient mots de passe, jetons de session et cookies en clair. Chiffrez-le ou supprimez-le après usage.
5. **Ignorer l’horloge du téléphone.** Un appareil dont la date est décalée rejette les certificats générés par le proxy, avec une erreur trompeuse. Vérifiez l’heure avant de chercher ailleurs.
6. **Utiliser un environnement Python périmé.** Python 3.10 est en fin de vie depuis le 1er octobre 2026 et une alpha comme 3.16.0a1 n’a rien à faire sur un poste d’audit. Restez sur une version stable récente.

## Dépannage : 10 problèmes fréquents et leurs solutions

La plupart des blocages tiennent à la confiance du certificat ou au chemin réseau. Parcourez cette liste dans l’ordre : elle va du plus courant au plus rare.

1. **Message d’erreur _Client TLS handshake failed_ (le client ne fait pas confiance au certificat du proxy).** Le client n’a pas installé l’autorité mitmproxy, ou l’a installée dans le mauvais magasin. Reprenez l’étape 4 pour le poste ou l’étape 5 pour Android.
2. **Rien n’apparaît dans mitmweb.** Le client n’utilise pas le proxy. Vérifiez l’adresse IP de la machine, le port 8080 et le pare-feu local, qui bloque souvent les connexions entrantes. Testez d’abord avec le `curl` de l’étape 3.
3. **Le téléphone se connecte mais les requêtes sont refusées.** La protection `block_global` limite le proxy aux adresses locales. Ajoutez `--set block_global=false` sur un réseau de test isolé.
4. **L’application Android ne montre aucun trafic HTTPS.** Elle cible l’API 24 ou plus et ignore les certificats utilisateur. Ajoutez la configuration de sécurité réseau de l’étape 5 dans la variante de débogage.
5. **L’application fonctionne sans proxy mais plante avec.** Épinglage de certificat probable. Désactivez-le en débogage sur votre propre code, ou documentez-le comme point positif.
6. **`pipx: command not found` ou `mitmproxy: command not found`.** Exécutez `pipx ensurepath` puis ouvrez un nouveau terminal pour que le dossier des binaires entre dans le PATH.
7. **Port déjà utilisé (`Address already in use`).** Une ancienne instance tourne encore. Changez de port avec `--listen-port 8082` ou arrêtez le processus fautif.
8. **L’addon n’est pas pris en compte.** Vérifiez que le fichier se termine par la liste `addons = [...]` et que vous le chargez avec `-s`. Une erreur de syntaxe Python est affichée au démarrage dans la console.
9. **Le trafic de certaines applications contourne le proxy.** Beaucoup de clients utilisent HTTP/3 sur UDP. Bloquez le port UDP 443 sur la passerelle de test pour les forcer à se replier sur HTTPS classique, ou passez en mode WireGuard.
10. **La commande `certutil` échoue sous Windows.** Ouvrez PowerShell en administrateur. Sans élévation, l’ajout dans le magasin racine de la machine est refusé.

Si un cas résiste, le forum d’aide du projet recense des centaines de situations, par exemple sur la liste des derniers sujets d’aide de la communauté mitmproxy. Joignez toujours la version affichée par `mitmproxy --version` et le message d’erreur exact quand vous posez une question.

## Astuces avancées pour des audits plus rapides

Une fois le cycle de base maîtrisé, quelques réglages font passer l’outil de la curiosité à l’instrument de travail. Le mode inverse (`--mode reverse:https://api.monapp.fr`) place mitmproxy devant un serveur précis, sans configurer aucun client : pratique pour inspecter les appels d’un service à un autre dans un environnement de recette. Le rejeu côté serveur (`--server-replay` avec un fichier de flux) permet de simuler une API déjà enregistrée, donc de tester une application hors ligne ou de reproduire un bug au bit près.

Pour partager un poste d’audit avec une équipe, protégez l’interface mitmweb par un mot de passe via l’option `web_password` et publiez-la derrière un reverse proxy. Notre guide sur [Traefik et Docker pour un reverse proxy HTTPS](https://tech-insider.org/fr/tutoriel-traefik-docker-reverse-proxy-https-2026/) montre comment terminer le TLS proprement devant ce type d’outil, mais n’exposez jamais le port du proxy lui-même sur Internet.

- **Automatisez en intégration continue.** Lancez `mitmdump` avec votre addon pendant les tests de bout en bout, puis faites échouer le pipeline si un nouvel hôte tiers apparaît dans le rapport.
- **Comparez deux versions de l’application.** Gardez le JSON de chaque release et utilisez `diff` ou `jq` pour repérer les nouveaux destinataires de données.
- **Modifiez à la volée.** Les options de modification d’en-têtes ou de corps servent à tester le comportement de l’application face à des réponses d’erreur ou à des contenus inattendus.
- **Gardez l’outil à jour.** Le projet publie des correctifs TLS et des vues de contenu chaque mois, et la 12.3.0 a même retiré des autorités de confiance. Un poste d’audit non mis à jour finit par produire des résultats faux.
- **Complétez avec un analyseur de paquets.** Mitmproxy lit le contenu des échanges HTTP(S), l’analyseur de paquets voit le reste du réseau (DNS, protocoles propriétaires). Les deux se complètent.

Le point à retenir : en une heure, vous passez de l’intuition (mon appli n’envoie rien de gênant) à un rapport daté qui nomme chaque destinataire. C’est cette preuve, plus que l’interception elle-même, qui a de la valeur lors d’un contrôle ou d’une revue de conformité.

## FAQ : mitmproxy et l’audit du trafic HTTPS

### Mitmproxy est-il légal ?

L’outil est libre et son usage est légal sur vos propres appareils, vos propres applications ou avec une autorisation écrite du propriétaire. Intercepter le trafic d’autrui sans accord relève de l’accès frauduleux et de l’atteinte au secret des correspondances. Gardez une trace de l’autorisation avant tout audit pour un client.

### Quelle version choisir en octobre 2026 ?

Prenez la dernière de la branche 12.3. La 12.3.0 date du 22 octobre 2026 et PyPI liste une 12.3.1 au 25 octobre. Côté Python, restez sur une version stable comme la 3.15.2 si elle figure parmi les versions déclarées compatibles, et évitez la 3.10 (fin de vie) comme la 3.16.0a1 (alpha).

### Mitmproxy est-il gratuit ?

Oui, c’est un projet open source sans offre payante officielle confirmée à ce jour. Les binaires, l’image Docker et le paquet PyPI se téléchargent sans abonnement.

### Pourquoi mon application refuse-t-elle de se connecter via le proxy ?

Dans la majorité des cas, soit le certificat n’est pas dans le bon magasin, soit l’application épingle son certificat. Sur Android, les applications récentes ignorent aussi les certificats installés par l’utilisateur sans configuration de sécurité réseau. Consultez la liste de dépannage ci-dessus pour distinguer les deux situations.

### Quelle différence entre mitmproxy et Wireshark ?

Wireshark capture les paquets au niveau du réseau et montre tous les protocoles, mais le contenu chiffré reste illisible sans clés de session. Mitmproxy travaille au niveau HTTP(S), déchiffre grâce à son autorité de certification et permet de modifier les échanges. Les deux répondent à des questions différentes.

### Peut-on intercepter du trafic iPhone ?

Oui, avec le même principe : proxy Wi-Fi manuel ou tunnel WireGuard, installation du certificat via `http://mitm.it`, puis activation de la confiance complète dans les réglages d’iOS. Les applications qui épinglent leurs certificats restent opaques, comme sur Android.

### Mitmproxy déchiffre-t-il tout le trafic de mon PC ?

Seulement celui qui passe par le proxy et dont le client fait confiance à son autorité. Un navigateur configuré à la main, un processus capturé en mode local ou un téléphone relié par WireGuard sont concernés. Le reste de la machine n’est pas touché tant que vous ne redirigez rien.

### Que faire du rapport pour le RGPD ?

Transmettez-le au délégué à la protection des données ou au juriste de l’entreprise. Il alimente le registre des traitements, la liste des sous-traitants et la vérification du consentement. Conservez-le avec la date, la version de l’application testée et celle de mitmproxy, et supprimez ensuite les captures brutes qui contiennent des données personnelles.

## Tendances

1. [Frigos Piratés en France : 50°C, Au Moins Six Enseignes Visées [2026]](https://tech-insider.org/fr/piratage-frigos-france-pourquoi-hackers-supermarches-2026/)
2. [Cyber Resilience Act : SBOM en 12 Étapes, 90 Min [2026]](https://tech-insider.org/fr/cyber-resilience-act-sbom-conformite-2026/)
3. [GitLeaks : Stopper 28,6M de Secrets en 13 Étapes [2026]](https://tech-insider.org/fr/gitleaks-scanner-secrets-git-2026/)
4. [Émulateur Switch 2 : NxEmu en 13 Étapes [2026]](https://tech-insider.org/fr/emulateur-switch-2-nxemu-2026/)
5. [Apple Intelligence en Chine : Qwen dès le 4 nov. [2026]](https://tech-insider.org/fr/apple-intelligence-chine-qwen-alibaba-ios-27-3-2026/)

![Nadia Dubois](https://tech-insider.org/wp-content/uploads/2026/03/ti-author-nadia.jpg)

#### [Nadia Dubois](https://tech-insider.org/fr/author/nadia-dubois/)

AI & Innovation Editor

Nadia Dubois est rédactrice IA & Innovation chez Tech Insider, où elle suit l'évolution rapide de l'intelligence artificielle. Elle a précédemment couvert l'IA et les startups pour La Tribune et contribué à la couverture européenne du MIT Technology Review. Nadia est spécialisée dans l'IA générative, la régulation de l'IA et l'intersection entre technologie et politique industrielle européenne. Elle est diplômée de Sciences Po Paris en linguistique computationnelle et journalisme.

[Voir tous les articles](https://tech-insider.org/fr/author/nadia-dubois/)