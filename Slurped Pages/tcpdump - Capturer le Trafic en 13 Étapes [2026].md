---
link: https://tech-insider.org/fr/tcpdump-capturer-analyser-trafic-reseau-linux-2026/
byline: Nadia Dubois
site: Tech Insider
date: 2026-11-05T10:09
excerpt: Installez tcpdump 4.99.7, écrivez des filtres BPF, faites tourner vos
  pcap et repérez scans et fuites DNS. Tutoriel en 13 étapes avec script
  complet.
slurped: 2026-11-05T12:08
title: "tcpdump : Capturer le Trafic en 13 Étapes [2026]"
---

5 November 2026

26 min de lecture

tcpdump reste l’outil de capture réseau que tout administrateur finit par ouvrir un soir d’incident. Au 5 novembre 2026, la version stable est la 4.99.7, publiée le 21 septembre 2026, et elle s’appuie sur [libpcap](https://www.tcpdump.org/manpages/pcap.3pcap.html) 1.10.7, sortie le 5 septembre 2026. Le programme est gratuit, open source, et son projet n’a annoncé ni abandon ni changement de nom.

1. [Prérequis et versions de tcpdump au 5 novembre 2026](https://tech-insider.org/fr/tcpdump-capturer-analyser-trafic-reseau-linux-2026/#toc-0)
2. [Étapes 1 et 2 : installer tcpdump et l’autoriser sans passer root](https://tech-insider.org/fr/tcpdump-capturer-analyser-trafic-reseau-linux-2026/#toc-1)
3. [Étapes 3 et 4 : lancer une première capture et lire la sortie](https://tech-insider.org/fr/tcpdump-capturer-analyser-trafic-reseau-linux-2026/#toc-2)
4. [Étape 5 : maîtriser les options qui comptent vraiment](https://tech-insider.org/fr/tcpdump-capturer-analyser-trafic-reseau-linux-2026/#toc-3)
5. [Étapes 6 et 7 : écrire des filtres BPF fiables](https://tech-insider.org/fr/tcpdump-capturer-analyser-trafic-reseau-linux-2026/#toc-4)
6. [Étape 8 : enregistrer en pcap et faire tourner les fichiers](https://tech-insider.org/fr/tcpdump-capturer-analyser-trafic-reseau-linux-2026/#toc-5)
7. [Étape 9 : relire, découper et résumer un fichier pcap](https://tech-insider.org/fr/tcpdump-capturer-analyser-trafic-reseau-linux-2026/#toc-6)
8. [Étape 10 : inspecter les charges utiles en clair](https://tech-insider.org/fr/tcpdump-capturer-analyser-trafic-reseau-linux-2026/#toc-7)
9. [Étape 11 : capturer à distance et dans des conteneurs](https://tech-insider.org/fr/tcpdump-capturer-analyser-trafic-reseau-linux-2026/#toc-8)
10. [Étape 12 : repérer un scan, une fuite DNS et un usurpateur ARP](https://tech-insider.org/fr/tcpdump-capturer-analyser-trafic-reseau-linux-2026/#toc-9)
11. [Étape 13 : le projet complet, une capture d’incident en un script](https://tech-insider.org/fr/tcpdump-capturer-analyser-trafic-reseau-linux-2026/#toc-10)

1. [Le script de capture d’incident](https://tech-insider.org/fr/tcpdump-capturer-analyser-trafic-reseau-linux-2026/#toc-11)
2. [Le service systemd d’anneau permanent](https://tech-insider.org/fr/tcpdump-capturer-analyser-trafic-reseau-linux-2026/#toc-12)
3. [Analyser l’anneau après un incident](https://tech-insider.org/fr/tcpdump-capturer-analyser-trafic-reseau-linux-2026/#toc-13)

13. [Erreurs courantes à éviter avec tcpdump](https://tech-insider.org/fr/tcpdump-capturer-analyser-trafic-reseau-linux-2026/#toc-14)
14. [Dépannage : 11 problèmes fréquents et leurs correctifs](https://tech-insider.org/fr/tcpdump-capturer-analyser-trafic-reseau-linux-2026/#toc-15)
15. [Conseils avancés et cadre d’usage responsable](https://tech-insider.org/fr/tcpdump-capturer-analyser-trafic-reseau-linux-2026/#toc-16)
16. [FAQ : tcpdump en 8 questions](https://tech-insider.org/fr/tcpdump-capturer-analyser-trafic-reseau-linux-2026/#toc-17)

1. [Related Coverage](https://tech-insider.org/fr/tcpdump-capturer-analyser-trafic-reseau-linux-2026/#toc-18)

Ce tutoriel vous mène de l’installation à un projet complet de capture d’incident, en 13 étapes et environ 60 minutes. Vous apprendrez à écrire des filtres BPF fiables, à faire tourner des fichiers pcap sans saturer un disque, à capturer à distance et à repérer un scan de ports ou une fuite DNS. Les captures produites s’ouvrent ensuite dans [Wireshark 4.6](https://tech-insider.org/fr/wireshark-analyser-trafic-reseau-2026/) pour une lecture graphique.

Tous les exemples utilisent les plages d’adresses réservées à la documentation (192.0.2.0/24, 198.51.100.0/24 et 203.0.113.0/24). Remplacez-les par vos propres adresses. Une règle s’applique avant toute commande : ne capturez que sur des réseaux dont vous avez la charge ou pour lesquels vous disposez d’une autorisation écrite.

Google · Sources préférées

Ne manquez aucune actu tech sur Google

Ajoutez Tech Insider une seule fois dans l'app Google pour retrouver nos articles dans vos suggestions.

[Ajouter](https://www.google.com/preferences/source?hl=fr&q=https%3A%2F%2Ftech-insider.org%2Ffr%2F)

## Prérequis et versions de tcpdump au 5 novembre 2026

Avant de taper la moindre commande, regardons où en est le projet. Le tableau suivant reprend les versions publiées sur le site officiel de The Tcpdump Group à la date de rédaction. Il distingue ce qui est stable de ce qui est en test, ce qui compte si vous compilez depuis les sources.

|Composant|Version|Statut|Date|
|---|---|---|---|
|tcpdump|4.99.7|Stable|21 septembre 2026|
|libpcap|1.10.7|Stable|5 septembre 2026|
|libpcap|1.11.0|Test (testing)|13 septembre 2026|
|tcpdump, branche de développement|5.0.0-PRE-GIT|Développement, citée par la page de manuel|Non publiée|
|Exigence de tcpdump 4.99.7|libpcap 1.10.5 ou plus récente|Nécessaire pour passer tous les tests|–|

Deux points à retenir. D’abord, libpcap 1.11.0 reste une version de test, donc évitez-la en production. Ensuite, la branche 5.0 n’existe pour l’instant que sous forme de développement : aucune sortie n’est annoncée, et nous n’avançons aucune date.

Le projet bouge encore. Le [rapport d’activité d’octobre 2026](https://seclists.org/tcpdump/2026/q4/68) recense 9 commits pour tcpdump et 46 pour libpcap, soit une maintenance régulière. Côté distributions, Arch Linux avait empaqueté la [version 4.99.7](https://archlinux.org/packages/extra-testing/x86_64/tcpdump/) le 25 octobre 2026. Les paquets stables de Debian et d’Ubuntu retardent souvent d’une ou deux versions mineures. Un recensement non officiel signale par exemple libpcap 1.10.5 sur Debian 13, ce qui reste compatible avec l’exigence de tcpdump 4.99.7.

Voici ce qu’il vous faut pour suivre le tutoriel :

- Une machine Linux (Debian 13, Ubuntu LTS récente, Fedora ou Arch), physique ou virtuelle, avec une interface réseau active.
- Un compte avec droits sudo, ou la possibilité d’attribuer des capacités au binaire (étape 2).
- tcpdump 4.99.x avec libpcap 1.10.5 ou plus récente. Une version plus ancienne fonctionne pour la plupart des exemples, mais certaines options modernes manqueront.
- Un espace libre suffisant dans /var/tmp pour les captures d’essai (quelques centaines de mégaoctets).
- Facultatif : Wireshark pour ouvrir les fichiers pcap, curl et dig (paquet dnsutils ou bind-utils) pour générer du trafic.
- Une autorisation explicite sur le réseau observé.

Comptez 60 minutes si vous déroulez toutes les étapes. Les étapes 1 à 5 prennent à peine un quart d’heure, le projet final (étape 13) en demande vingt.

## Étapes 1 et 2 : installer tcpdump et l’autoriser sans passer root

**Étape 1 : installer le paquet.** Sur toutes les distributions courantes, tcpdump se trouve dans les dépôts officiels. Choisissez la commande qui correspond à votre système.

```
# Debian et Ubuntu
sudo apt update && sudo apt install -y tcpdump

# Fedora, RHEL et dérivés
sudo dnf install -y tcpdump

# Arch Linux
sudo pacman -S tcpdump

# Alpine
sudo apk add tcpdump

# Vérification
tcpdump --version
```

La commande de vérification affiche deux lignes qui nous intéressent : la version de tcpdump et celle de libpcap.

```
tcpdump version 4.99.x
libpcap version 1.10.x (with TPACKET_V3)
```

Les numéros exacts dépendent de votre distribution. Si vous voulez absolument la 4.99.7, compilez-la depuis les sources : installez les outils de build et le paquet de développement libpcap, récupérez l’archive sur la page de téléchargement du projet, puis lancez la séquence classique.

```
sudo apt install -y build-essential libpcap-dev
tar xzf tcpdump-4.99.7.tar.gz
cd tcpdump-4.99.7
./configure && make
sudo make install
hash -r && tcpdump --version
```

Le binaire compilé atterrit dans /usr/local, et il passe devant celui de la distribution dans le PATH. L’instruction hash -r vide le cache du shell pour qu’il le trouve.

**Étape 2 : capturer sans être root.** Ouvrir une interface en mode brut exige deux capacités Linux : CAP_NET_RAW et CAP_NET_ADMIN. Vous pouvez soit préfixer chaque commande par sudo, soit confier ces capacités au binaire et en réserver l’usage à un groupe. La seconde option évite de saisir un mot de passe cent fois pendant une investigation, mais elle élargit la surface d’attaque, donc réservez-la à des machines de laboratoire ou à un groupe très restreint.

```
TCPDUMP="$(readlink -f "$(command -v tcpdump)")"
sudo groupadd --system pcap
sudo chgrp pcap "$TCPDUMP"
sudo chmod 750 "$TCPDUMP"
sudo setcap cap_net_raw,cap_net_admin=eip "$TCPDUMP"
sudo usermod -aG pcap "$USER"
getcap "$TCPDUMP"
```

```
/usr/bin/tcpdump cap_net_admin,cap_net_raw=eip
```

Déconnectez-vous puis reconnectez-vous pour que l’appartenance au groupe pcap prenne effet. Testez avec tcpdump -D, sans sudo. Si la liste des interfaces s’affiche, la configuration fonctionne. Attention : une mise à jour du paquet remplace le binaire et efface les capacités. Relancez alors la commande setcap, ou mieux, placez-la dans un hook de votre gestionnaire de paquets.

## Étapes 3 et 4 : lancer une première capture et lire la sortie

**Étape 3 : repérer l’interface et capturer dix paquets.** L’option -D liste les interfaces que libpcap sait ouvrir. Repérez celle qui porte votre adresse IP, souvent eth0, ens18 ou enp3s0. Générez ensuite un peu de trafic dans un second terminal avec [Nmap](https://tech-insider.org/fr/nmap-scanner-reseau-tutoriel-2026/), ping ou curl, afin d’avoir quelque chose à observer.

```
sudo tcpdump -D
sudo tcpdump -i eth0 -n -c 10

# dans un autre terminal
curl -s https://example.com -o /dev/null
ping -c 3 192.0.2.1
```

```
1: eth0 [Up, Running, Connected]
2: any (Pseudo-device that captures on all interfaces) [Up, Running]
3: lo [Up, Running, Loopback]

tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
14:02:11.482913 IP 192.0.2.10.51522 > 198.51.100.7.443: Flags [S], seq 3128410221, win 64240, options [mss 1460,sackOK,TS val 1094422 ecr 0,nop,wscale 7], length 0
14:02:11.497204 IP 198.51.100.7.443 > 192.0.2.10.51522: Flags [S.], seq 881204411, ack 3128410222, win 65160, length 0
14:02:11.497251 IP 192.0.2.10.51522 > 198.51.100.7.443: Flags [.], ack 1, win 502, length 0
```

Le pseudo-périphérique any capture toutes les interfaces à la fois. Il est pratique pour un premier diagnostic, mais il remplace l’en-tête Ethernet par un en-tête Linux cooked, ce qui fait disparaître les adresses MAC et les étiquettes VLAN. Pour étudier la couche 2, visez une interface précise.

- **[S]** : SYN, ouverture de connexion.
- **[S.]** : SYN et ACK, réponse du serveur. Le point seul signifie ACK.
- **[P.]** : PSH et ACK, envoi de données.
- **[F.]** : FIN et ACK, fermeture propre.
- **[R]** ou **[R.]** : RST, rupture brutale ou port fermé.

Lisez maintenant les trois lignes de l’exemple comme une histoire. Le client envoie un SYN, le serveur répond SYN-ACK, le client confirme avec un ACK : la poignée de main en trois temps est complète. Le champ seq donne le numéro de séquence (relatif après le premier paquet), ack accuse réception, win annonce la fenêtre de réception et length indique la taille de la charge utile TCP. Une longueur de zéro signale un paquet de contrôle sans données.

Un piège classique guette ici. Sans l’option -n, tcpdump tente de résoudre chaque adresse en nom d’hôte et chaque port en nom de service. Les requêtes DNS inverses ralentissent l’affichage, polluent la capture avec du trafic que vous avez vous-même déclenché et masquent les adresses brutes dont vous avez besoin. Prenez l’habitude de lancer -n, voire -nn pour désactiver aussi la conversion des numéros de port.

## Étape 5 : maîtriser les options qui comptent vraiment

La page de manuel de tcpdump compte des dizaines d’options, mais une douzaine suffit pour la grande majorité des situations. Le tableau ci-dessous les regroupe par usage. Gardez-le sous la main pendant les étapes suivantes.

|Option|Effet|Quand l’utiliser|
|---|---|---|
|-i interface|Choisit l’interface (any pour toutes)|Toujours, pour éviter l’ambiguïté|
|-n et -nn|Pas de résolution de noms, puis pas de noms de ports|Quasi systématiquement|
|-c N|S’arrête après N paquets|Échantillons rapides, scripts|
|-s 0|Capture le paquet entier (taille de capture illimitée)|Quand vous gardez la charge utile|
|-v, -vv|Détaille TTL, identifiants, options IP|Diagnostic de fragmentation ou de routage|
|-e|Affiche l’en-tête de couche 2 (MAC, VLAN)|ARP, VLAN, pannes de commutateur|
|-tttt|Horodatage lisible avec la date|Corrélation avec des journaux|
|-A, -X, -XX|Charge utile en ASCII ou en hexadécimal|Protocoles en clair, étape 10|
|-l|Sortie ligne par ligne (tampon de ligne)|Avant un pipe vers grep ou awk|
|-w fichier, -r fichier|Écrit ou relit un fichier pcap|Captures longues, partage avec Wireshark|
|-C, -G, -W|Rotation par taille, par durée, limite de fichiers|Captures continues, étape 8|
|-B Ko|Taille du tampon noyau|Réseau chargé, paquets perdus|
|-Q in\|out|Filtre par direction (Linux)|Séparer l’entrant du sortant|

Deux options méritent un mot de plus. L’option -s fixe la taille de capture par paquet. Les versions récentes utilisent par défaut 262144 octets, comme le montre la bannière affichée à l’étape 3, ce qui suffit à garder les paquets entiers. Si un vieux script impose -s 96 pour économiser de la place, vous perdrez la charge utile et vous croirez à un réseau muet. L’option -l, elle, évite un comportement déroutant : sans elle, tcpdump met sa sortie en tampon lorsqu’elle part dans un pipe, et vous attendez des minutes avant de voir apparaître la première ligne.

```
# Capture lisible, date complète, 20 paquets, sans résolution de noms
sudo tcpdump -i eth0 -nn -tttt -c 20

# Sortie en continu vers grep (note le -l)
sudo tcpdump -i eth0 -nn -l 'tcp port 22' | grep --line-buffered 'Flags \[S\]'

# Seulement le trafic entrant, avec les adresses MAC
sudo tcpdump -i eth0 -nn -e -Q in -c 10
```

Pour la première commande, la sortie ressemble à ceci :

```
2026-11-05 14:10:42.118305 IP 192.0.2.10.41234 > 192.0.2.53.53: 31842+ A? example.com. (29)
2026-11-05 14:10:42.131877 IP 192.0.2.53.53 > 192.0.2.10.41234: 31842 1/0/0 A 198.51.100.7 (45)
```

## Étapes 6 et 7 : écrire des filtres BPF fiables

**Étape 6 : les filtres de base.** Sur un serveur actif, une capture sans filtre produit des milliers de lignes par seconde, et personne ne les lit. Le filtre se place en fin de commande, entre apostrophes. libpcap le compile en bytecode BPF, une architecture de filtrage décrite par Steven McCanne et Van Jacobson au Usenix de l’hiver 1993. Le noyau exécute ce bytecode avant de copier le paquet vers l’espace utilisateur, ce qui rend le filtrage économique même à débit élevé.

Voici les primitives à connaître, chacune combinable avec and, or et not.

|Objectif|Filtre|
|---|---|
|Tout le trafic d’un hôte|host 192.0.2.10|
|Source ou destination seulement|Non communiqué|
|Un sous-réseau|net 192.0.2.0/24|
|Un port, ou une plage|port 53 ou portrange 8000-8100|
|Un protocole|tcp, udp, icmp, arp, ip6|
|Exclure sa propre session SSH|not port 22|
|Une adresse MAC|ether host 00:00:5e:00:53:01|
|Un VLAN|vlan 100|
|Selon la taille du paquet|greater 1000 ou less 64|
|Combinaison avec parenthèses|‘host 192.0.2.10 and (port 80 or port 443)’|

Les exemples de la page de manuel officielle suivent la même logique, par exemple pour afficher les paquets envoyés depuis 192.0.2.1 vers le port 53.

```
sudo tcpdump -n 'src host 192.0.2.1 and port 53'

# Parenthèses obligatoires dès qu'on mélange and et or
sudo tcpdump -nn 'host 192.0.2.10 and (port 80 or port 443)'

# Tout sauf SSH et DNS
sudo tcpdump -nn -i eth0 'not port 22 and not port 53'
```

Les parenthèses posent le premier piège. Le shell les interprète, donc entourez toujours l’expression complète d’apostrophes simples. Ensuite, la priorité de and sur or surprend souvent : host A and port 80 or port 443 ne signifie pas ce que l’œil lit. Parenthésez systématiquement.

**Étape 7 : filtrer sur les drapeaux TCP et sur le contenu.** BPF sait aussi inspecter des octets précis. L’accès aux drapeaux TCP passe par l’expression tcp[tcpflags], comparée à des constantes nommées. C’est ainsi que l’on isole les ouvertures de connexion, la base de la détection de scans.

```
# Seulement les SYN initiaux (sans ACK)
sudo tcpdump -nn -i eth0 'tcp[tcpflags] & (tcp-syn|tcp-ack) == tcp-syn'

# Seulement les RST (connexions refusées ou coupées)
sudo tcpdump -nn -i eth0 'tcp[tcpflags] & tcp-rst != 0'

# Requêtes ping uniquement
sudo tcpdump -nn -i eth0 'icmp[icmptype] == icmp-echo'

# Requêtes HTTP GET en clair (les 4 octets "GET " en hexadécimal)
sudo tcpdump -nn -A -i eth0 'tcp dst port 80 and (tcp[((tcp[12:1] & 0xf0) >> 2):4] = 0x47455420)'

# Premier paquet TLS ClientHello (type 0x16, handshake 0x01)
sudo tcpdump -nn -i eth0 'tcp port 443 and tcp[((tcp[12] & 0xf0) >> 2)] = 0x16 and tcp[((tcp[12] & 0xf0) >> 2) + 5] = 0x01'
```

L’expression ((tcp[12] & 0xf0) >> 2) calcule la longueur de l’en-tête TCP, donc l’offset où commence la charge utile. Elle semble cryptique, mais vous la copiez une fois et vous la gardez dans vos notes. Elle ne fonctionne que sur IPv4. Pour IPv6, les en-têtes d’extension compliquent le calcul, et mieux vaut capturer large puis filtrer à la relecture.

Pour vérifier qu’un filtre dit bien ce que vous pensez, affichez son bytecode avec l’option -d. L’option -O désactive l’optimiseur de filtres, utile pour comparer le comportement si un résultat vous semble faux. Le dépôt libpcap discute d’ailleurs en ce moment (fin octobre 2026) d’une correction dans l’optimiseur BPF, ce qui rappelle qu’un filtre complexe mérite toujours un test sur un trafic connu.

```
sudo tcpdump -d 'tcp port 22'
sudo tcpdump -O -nn -c 5 'tcp port 22'
```

Quand vos filtres deviennent nombreux et que vous voulez des journaux de connexions plutôt que des paquets bruts, passez à un moteur d’analyse continue comme [Zeek](https://tech-insider.org/fr/zeek-nsm-surveillance-reseau-tutoriel-2026/). tcpdump garde l’avantage pour l’urgence : il est déjà installé presque partout.

## Étape 8 : enregistrer en pcap et faire tourner les fichiers

Lire des paquets à l’écran suffit pour un diagnostic de deux minutes. Pour une investigation, vous voulez un fichier. L’option -w écrit au format pcap, relisible par tcpdump, Wireshark et la plupart des outils de détection. Arrêtez la capture avec Ctrl+C : tcpdump affiche alors un bilan à la fermeture.

```
mkdir -p /var/tmp/pcap
sudo tcpdump -i eth0 -nn -s 0 -w /var/tmp/pcap/web.pcap 'port 80 or port 443'
# ... Ctrl+C
sudo chown "$USER" /var/tmp/pcap/web.pcap
ls -lh /var/tmp/pcap/web.pcap
```

```
tcpdump: listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
^C1873 packets captured
1873 packets received by filter
0 packets dropped by kernel
-rw-r--r-- 1 root root 1.4M Nov  5 14:22 /var/tmp/pcap/web.pcap
```

La ligne qui compte est celle des paquets perdus. Un compteur de zéro indique que le noyau a suivi. S’il grimpe, passez à la section de dépannage pour augmenter le tampon avec -B.

Sur une machine qui capture pendant des heures, un fichier unique finit par saturer le disque. Trois options pilotent la rotation, et elles ne se combinent pas comme on le croit :

- **-C taille** ouvre un nouveau fichier dès que le courant dépasse la taille indiquée en millions d’octets.
- **-G secondes** ouvre un nouveau fichier à intervalle fixe. Le nom doit alors contenir des motifs strftime (%Y%m%d-%H%M%S).
- **-W nombre** limite le nombre de fichiers. Avec -C seul, il crée un anneau qui écrase les plus anciens. Avec -G, tcpdump s’arrête au lieu de recycler une fois la limite atteinte.

```
# Anneau de 10 fichiers de 100 Mo maximum (ring.pcap00 à ring.pcap09)
sudo tcpdump -i eth0 -nn -s 0 -w /var/tmp/pcap/ring.pcap -C 100 -W 10 -Z root 'not port 22'

# Un fichier toutes les 5 minutes, nom daté, compression à la fermeture
sudo tcpdump -i eth0 -nn -s 0 -G 300 -w '/var/tmp/pcap/cap-%Y%m%d-%H%M%S.pcap' -z gzip -Z root 'not port 22'
```

Notez l’option -Z root. Quand tcpdump démarre en root, il abandonne ses privilèges après avoir ouvert l’interface et bascule vers un utilisateur sans droits, souvent nommé tcpdump sur Debian et Ubuntu. Si votre répertoire de sortie n’appartient pas à cet utilisateur, l’écriture échoue avec une erreur de permission. Vous réglez le problème soit en donnant le répertoire à cet utilisateur, soit en forçant -Z root dans un répertoire protégé.

## Étape 9 : relire, découper et résumer un fichier pcap

Un fichier pcap ne coûte rien à relire, et c’est là que tcpdump brille : il applique n’importe quel filtre à une capture existante, sans rien modifier. L’option -r lit le fichier, et un filtre en fin de commande ne garde que les paquets utiles. Vous pouvez ensuite réécrire ce sous-ensemble avec -w pour le transmettre à un collègue sans exposer le reste du trafic.

```
# Relire en filtrant sur un hôte
tcpdump -nn -r /var/tmp/pcap/web.pcap 'host 198.51.100.7' | head

# Compter les paquets d'un type
tcpdump -nn -r /var/tmp/pcap/web.pcap 'tcp[tcpflags] & tcp-rst != 0' 2>/dev/null | wc -l

# Extraire un sous-ensemble dans un nouveau fichier
tcpdump -nn -r /var/tmp/pcap/web.pcap -w /var/tmp/pcap/suspect.pcap 'host 203.0.113.50'

# Ajouter les dates complètes à la relecture
tcpdump -nn -tttt -r /var/tmp/pcap/suspect.pcap | head -5
```

Pour classer les machines les plus bavardes, enchaînez les outils Unix. Avec l’option -q, tcpdump réduit chaque ligne au minimum, et awk isole la source.

```
tcpdump -nn -q -r /var/tmp/pcap/web.pcap 2>/dev/null \
  | awk '$2=="IP"{split($3,s,"."); print s[1]"."s[2]"."s[3]"."s[4]}' \
  | sort | uniq -c | sort -rn | head -5
```

```
    912 192.0.2.10
    611 198.51.100.7
    204 203.0.113.50
     97 192.0.2.53
     49 198.51.100.21
```

Le même fichier s’ouvre tel quel dans Wireshark. La répartition du travail est simple : tcpdump capture et filtre en ligne de commande, y compris sur un serveur sans interface graphique, et Wireshark prend le relais pour suivre un flux TCP, reconstruire des fichiers ou tracer des graphiques. Notre [guide Wireshark en 12 étapes](https://tech-insider.org/fr/wireshark-analyser-reseau-2026/) détaille cette seconde moitié du travail. Si Wireshark est installé, ses utilitaires capinfos (statistiques d’un fichier), editcap (découpage) et mergecap (fusion) complètent utilement la boîte à outils.

## Étape 10 : inspecter les charges utiles en clair

Avec -A, tcpdump imprime chaque paquet en ASCII, et avec -X il ajoute un affichage hexadécimal à côté. Sur un protocole sans chiffrement (HTTP simple, FTP, Telnet, SMTP non protégé, DNS), vous lisez directement les requêtes, les identifiants et parfois des mots de passe. Voilà pourquoi ces protocoles ont disparu des réseaux sérieux, et pourquoi cette étape sert surtout à démontrer ce qu’un attaquant voit.

```
# HTTP en clair : voir les en-têtes et les URL
sudo tcpdump -i eth0 -nn -A -s 0 'tcp port 80 and (((ip[2:2] - ((ip[0]&0xf)<<2)) - ((tcp[12]&0xf0)>>2)) != 0)'

# Même chose en hexadécimal, sans l'en-tête Ethernet
sudo tcpdump -i eth0 -nn -X -c 3 'tcp port 80'
```

```
14:31:07.220114 IP 192.0.2.10.55014 > 198.51.100.7.80: Flags [P.], seq 1:79, ack 1, win 502, length 78: HTTP: GET /login HTTP/1.1
E..vl.@.@....
.....
.....Y.P......GET /login HTTP/1.1
Host: demo.example.net
User-Agent: curl/8.x
Accept: */*
```

Le filtre long de la première commande ne garde que les paquets qui transportent des données. Il soustrait la longueur des en-têtes IP et TCP de la longueur totale et écarte ainsi les paquets de contrôle vides, qui encombrent l’affichage.

Sur HTTPS, la charge utile reste chiffrée et -A n’affiche que du bruit. Vous pouvez toutefois lire des métadonnées utiles : adresses, ports, volumes, durées, et le nom du serveur demandé dans le ClientHello quand il circule en clair (le filtre de l’étape 7 isole ce paquet). Pour voir le contenu déchiffré d’une application dont vous contrôlez les clés, un proxy d’interception comme [mitmproxy](https://tech-insider.org/fr/mitmproxy-auditer-trafic-https-application-2026/) convient mieux que tcpdump.

Pensez aussi au revers de la médaille : un fichier pcap contient ce que vous avez capturé, mots de passe compris. Stockez-le dans un répertoire en mode 700, limitez sa durée de conservation et chiffrez-le avant de l’envoyer à un tiers.

## Étape 11 : capturer à distance et dans des conteneurs

Le trafic qui vous intéresse passe rarement par la machine où vous travaillez. Trois situations reviennent : un serveur distant, un conteneur Docker et un pod [Kubernetes](https://tech-insider.org/fr/category/cloud-computing/). Dans chaque cas, le principe reste le même : lancer tcpdump là où le trafic circule.

**Capture distante par SSH.** La commande ci-dessous exécute tcpdump sur le serveur, envoie le flux pcap brut sur la sortie standard et le redirige vers un fichier local ou vers Wireshark. L’option -U vide le tampon à chaque paquet. Excluez impérativement le port SSH, sinon la capture capture sa propre transmission et boucle sur elle-même.

```
# Vers un fichier local
ssh [email protected] 'sudo tcpdump -i eth0 -U -s 0 -w - not port 22' > remote.pcap

# Directement dans Wireshark
ssh [email protected] 'sudo tcpdump -i eth0 -U -s 0 -w - not port 22' | wireshark -k -i -

# Affichage texte immédiat
ssh [email protected] 'sudo tcpdump -i eth0 -nn -l "port 53"'
```

Prévoyez une règle sudo sans mot de passe limitée à cette commande sur le serveur, car la session ne peut pas demander de saisie interactive en mode flux.

**Conteneurs.** Un conteneur possède son propre espace de noms réseau. Depuis l’hôte, entrez dans cet espace avec nsenter, ce qui évite d’installer tcpdump dans l’image.

```
PID="$(docker inspect -f '{{.State.Pid}}' web)"
sudo nsenter -t "$PID" -n tcpdump -i eth0 -nn -c 20 'port 80'

# Pod Kubernetes : conteneur éphémère avec une boîte à outils réseau
kubectl debug -it pod/web-0 --image=nicolaka/netshoot --target=app -- tcpdump -nn -i any -c 20
```

Dans un pod, le conteneur éphémère partage l’espace de noms réseau du conteneur ciblé. Vérifiez avant tout que votre cluster autorise les conteneurs de débogage et que la politique de sécurité accepte l’image utilisée.

## Étape 12 : repérer un scan, une fuite DNS et un usurpateur ARP

tcpdump ne détecte rien tout seul, mais quelques filtres et une chaîne de commandes transforment son flux en indicateurs lisibles. Voici quatre recettes pour un analyste qui n’a rien d’autre sous la main.

**Scan de ports.** Un scan SYN envoie énormément d’ouvertures de connexion depuis une même source vers des ports variés. Comptez les SYN par source sur un échantillon de 2000 paquets, et une adresse isolée en tête de classement attire l’œil.

```
sudo tcpdump -nn -i eth0 -c 2000 'tcp[tcpflags] == tcp-syn' 2>/dev/null \
  | awk '{split($3,a,"."); print a[1]"."a[2]"."a[3]"."a[4]}' \
  | sort | uniq -c | sort -rn | head -5
```

```
   1804 203.0.113.99
     71 192.0.2.77
     38 192.0.2.10
     12 198.51.100.21
      9 192.0.2.54
```

**Fuite ou tunnel DNS.** Un malware qui exfiltre des données par DNS génère des noms de domaine très longs ou très nombreux vers un même domaine. Extrayez les noms demandés et classez-les par fréquence, puis cherchez les étiquettes de plus de 50 caractères.

```
# Noms les plus demandés
sudo tcpdump -nn -i eth0 -l 'udp dst port 53' 2>/dev/null \
  | awk '{for(i=1;i<=NF;i++) if($i ~ /^(A|AAAA|TXT|MX|ANY)\?$/) print $(i+1)}' \
  | sort | uniq -c | sort -rn | head

# Noms suspects par leur longueur
sudo tcpdump -nn -i eth0 -l 'udp dst port 53' 2>/dev/null \
  | awk '{for(i=1;i<=NF;i++) if($i ~ /^(A|AAAA|TXT|MX|ANY)\?$/ && length($(i+1))>50) print $(i+1)}'
```

Les requêtes de type TXT vers des sous-domaines à l’allure aléatoire méritent une enquête. Les résolveurs publics et les CDN génèrent aussi des noms longs légitimes, donc confirmez avec le contexte avant de conclure.

**Usurpation ARP.** Sur un réseau local, un attaquant peut répondre aux requêtes ARP avec sa propre adresse MAC. Capturez l’ARP avec les adresses de couche 2 et repérez une même IP annoncée par deux MAC.

```
sudo tcpdump -nn -e -i eth0 -c 50 arp
```

```
14:40:01.100210 00:00:5e:00:53:01 > ff:ff:ff:ff:ff:ff, ethertype ARP (0x0806), length 42: Request who-has 192.0.2.1 tell 192.0.2.10, length 28
14:40:01.100980 00:00:5e:00:53:01 > 00:00:5e:00:53:0a, ethertype ARP (0x0806), length 42: Reply 192.0.2.1 is-at 00:00:5e:00:53:01, length 28
14:40:03.512004 00:00:5e:00:53:66 > 00:00:5e:00:53:0a, ethertype ARP (0x0806), length 42: Reply 192.0.2.1 is-at 00:00:5e:00:53:66, length 28
```

Ici, la passerelle 192.0.2.1 est annoncée par deux adresses MAC différentes, 00:00:5e:00:53:01 puis 00:00:5e:00:53:66. Sauf cas de redondance connu, c’est un signal d’alerte.

**Balises régulières (beaconing).** Un poste infecté contacte souvent son serveur de commande à intervalle fixe. Filtrez les ouvertures de connexion vers l’adresse suspecte avec l’horodatage complet, puis regardez l’écart entre les lignes.

```
sudo tcpdump -nn -tttt -i eth0 'dst host 203.0.113.50 and tcp[tcpflags] == tcp-syn'
```

Des SYN toutes les 60 secondes, à la seconde près, ne ressemblent pas à un humain qui navigue. Pour industrialiser ces contrôles sur tout un réseau, des plateformes comme [Security Onion](https://tech-insider.org/fr/security-onion-surveillance-reseau-nsm-2026/) automatisent la capture, l’indexation et la corrélation. tcpdump reste le premier réflexe quand la plateforme n’est pas encore déployée ou qu’elle ne voit pas le segment concerné.

## Étape 13 : le projet complet, une capture d’incident en un script

Réunissons tout dans deux livrables : un script de capture ponctuelle qui produit un dossier d’incident prêt à transmettre, et un service systemd qui garde un anneau de captures en permanence, sans tourner en root.

### Le script de capture d’incident

Enregistrez ce fichier sous /usr/local/bin/tcpdump-ir.sh. Il prend l’interface, une durée en secondes et un filtre optionnel. Il crée un dossier daté en mode 700, enregistre en tranches d’une minute, calcule les empreintes SHA-256, produit un résumé et archive le tout.

```
#!/usr/bin/env bash
set -euo pipefail

IFACE="${1:?usage: $0 INTERFACE [DUREE_S] [FILTRE_BPF]}"
DURATION="${2:-300}"
FILTER="${3:-not port 22}"
OUTDIR="/var/tmp/ir-capture/$(hostname -s)-$(date +%Y%m%d-%H%M%S)"

umask 077
mkdir -p "$OUTDIR"

echo "Capture sur $IFACE pendant ${DURATION}s, filtre : $FILTER"
timeout --signal=INT "$DURATION" \
  tcpdump -i "$IFACE" -nn -s 0 -B 8192 -G 60 -Z root \
          -w "$OUTDIR/capture-%H%M%S.pcap" \
          "$FILTER" 2> "$OUTDIR/tcpdump.log" || true

cd "$OUTDIR"
sha256sum capture-*.pcap > SHA256SUMS

{
  echo "== Dossier : $OUTDIR"
  echo "== Fichiers : $(ls capture-*.pcap | wc -l)"
  echo
  echo "== 10 sources les plus bavardes"
  for f in capture-*.pcap; do tcpdump -nn -q -r "$f" 2>/dev/null; done \
    | awk '$2=="IP"{split($3,s,"."); print s[1]"."s[2]"."s[3]"."s[4]}' \
    | sort | uniq -c | sort -rn | head -10
  echo
  echo "== SYN sans ACK par source"
  for f in capture-*.pcap; do tcpdump -nn -r "$f" 'tcp[tcpflags] == tcp-syn' 2>/dev/null; done \
    | awk '{split($3,a,"."); print a[1]"."a[2]"."a[3]"."a[4]}' \
    | sort | uniq -c | sort -rn | head -10
} > resume.txt

tar czf "$OUTDIR.tar.gz" -C "$(dirname "$OUTDIR")" "$(basename "$OUTDIR")"
echo "Archive : $OUTDIR.tar.gz"
cat resume.txt
```

```
sudo chmod 750 /usr/local/bin/tcpdump-ir.sh
sudo /usr/local/bin/tcpdump-ir.sh eth0 180 'not port 22'
```

```
Capture sur eth0 pendant 180s, filtre : not port 22
Archive : /var/tmp/ir-capture/srv01-20261105-144500.tar.gz
== Dossier : /var/tmp/ir-capture/srv01-20261105-144500
== Fichiers : 3

== 10 sources les plus bavardes
   4120 192.0.2.10
   2203 198.51.100.7
    318 203.0.113.50

== SYN sans ACK par source
     41 192.0.2.10
      6 203.0.113.50
```

Les empreintes SHA-256 garantissent que les fichiers transmis à un analyste n’ont pas bougé depuis la collecte. Si l’un de ces fichiers pcap contient un exécutable extrait du trafic, passez-le dans [VirusTotal](https://tech-insider.org/fr/virustotal-analyser-fichier-url-suspects-api-vt-cli-2026/) pour une première réputation, sans jamais l’exécuter sur une machine de production.

### Le service systemd d’anneau permanent

Créez d’abord un utilisateur système dédié, puis l’unité /etc/systemd/system/pcap-ring.service. L’unité accorde les deux capacités nécessaires par la directive AmbientCapabilities, ce qui évite de lancer le processus en root. Remplacez eth0 par votre interface.

```
sudo useradd --system --no-create-home --shell /usr/sbin/nologin pcap

sudo tee /etc/systemd/system/pcap-ring.service >/dev/null <<'EOF'
[Unit]
Description=Anneau de capture reseau tcpdump
After=network-online.target
Wants=network-online.target

[Service]
User=pcap
Group=pcap
AmbientCapabilities=CAP_NET_RAW CAP_NET_ADMIN
CapabilityBoundingSet=CAP_NET_RAW CAP_NET_ADMIN
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
StateDirectory=pcap
StateDirectoryMode=0750
ExecStart=/usr/bin/tcpdump -i eth0 -nn -s 128 -B 4096 -w /var/lib/pcap/ring.pcap -C 100 -W 20 not port 22
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now pcap-ring.service
systemctl status pcap-ring.service --no-pager
sudo ls -lh /var/lib/pcap/
```

```
● pcap-ring.service - Anneau de capture reseau tcpdump
     Loaded: loaded (/etc/systemd/system/pcap-ring.service; enabled)
     Active: active (running)

-rw-r--r-- 1 pcap pcap  42M Nov  5 14:52 ring.pcap00
-rw-r--r-- 1 pcap pcap 100M Nov  5 14:49 ring.pcap01
```

Le choix de -s 128 est volontaire : il conserve les en-têtes et le début de charge utile, ce qui suffit à reconstituer les flux et à repérer les anomalies tout en divisant l’occupation disque. Passez à -s 0 si vous devez récupérer le contenu complet. Avec -C 100 et -W 20, l’anneau occupe au plus environ 2 Go et les plus anciens fichiers sont écrasés.

### Analyser l’anneau après un incident

Quand une alerte tombe, copiez les fichiers de la fenêtre concernée avant que l’anneau ne les écrase, puis travaillez sur la copie.

```
sudo mkdir -p /var/tmp/incident && sudo cp /var/lib/pcap/ring.pcap* /var/tmp/incident/
cd /var/tmp/incident
for f in ring.pcap*; do tcpdump -nn -tttt -r "$f" 'host 203.0.113.50' 2>/dev/null; done | sort | head -20
```

## Erreurs courantes à éviter avec tcpdump

Sept erreurs reviennent presque à chaque session de dépannage. Les repérer d’avance vous fait gagner une demi-heure à chaque fois.

- **Oublier -n.** Les résolutions DNS inverses ralentissent l’affichage et ajoutent du trafic parasite à la capture que vous analysez.
- **Capturer sur any en attendant la couche 2.** Le pseudo-périphérique remplace l’en-tête Ethernet, donc -e n’affiche ni MAC ni VLAN. Ciblez l’interface physique.
- **Capturer sa propre session SSH.** Sans not port 22, chaque paquet affiché génère un paquet SSH capturé à son tour. L’écran déborde, et la capture se noie dans son propre bruit.
- **Mélanger and et or sans parenthèses.** La précédence des opérateurs produit des filtres qui capturent plus ou moins que prévu. Parenthésez et entourez le tout d’apostrophes.
- **Réduire la taille de capture sans le savoir.** Un ancien alias avec -s 96 coupe les charges utiles. Vérifiez la ligne snapshot length de la bannière.
- **Croire qu’un pcap est inoffensif.** Il contient mots de passe, jetons et données personnelles. Chiffrez, restreignez les droits et supprimez après usage.
- **Attendre de tcpdump qu’il déchiffre TLS.** Il capture les paquets, pas les clés. Sans export de clés de session côté client, la charge utile reste illisible.

## Dépannage : 11 problèmes fréquents et leurs correctifs

1. **Erreur « You don’t have permission to capture on that device ».** Votre utilisateur n’a pas les capacités. Utilisez sudo, ou reprenez l’étape 2 et vérifiez avec getcap que le binaire porte cap_net_raw et cap_net_admin. Pensez aussi à rouvrir votre session après l’ajout au groupe pcap.
2. **« No such device exists » ou « no suitable device found ».** Le nom d’interface est faux. Lancez tcpdump -D ou ip -br link et recopiez le nom exact. Les noms prévisibles (ens18, enp3s0) remplacent souvent eth0.
3. **« syntax error in filter expression ».** Le filtre est mal formé ou le shell a mangé des caractères. Entourez-le d’apostrophes simples, vérifiez les parenthèses, et testez-le avec tcpdump -d.
4. **La capture affiche « 0 packets captured ».** Le filtre exclut tout, l’interface n’est pas la bonne, ou le trafic ne passe pas par cette machine. Retirez le filtre, testez sur lo avec un ping local, puis réintroduisez les conditions une par une.
5. **« Permission denied » à l’écriture du fichier pcap.** Après l’ouverture de l’interface, tcpdump abandonne ses privilèges vers un utilisateur sans droits. Écrivez dans un répertoire qu’il peut modifier, ou ajoutez -Z root. Sur Debian et Ubuntu, un profil AppArmor peut en plus limiter les chemins d’écriture autorisés, donc essayez /var/tmp pour tester.
6. **Le compteur « packets dropped by kernel » grimpe.** Le noyau reçoit plus vite que tcpdump ne lit. Augmentez le tampon avec -B 8192 (en kilo-octets), affinez le filtre, passez à -s 128 si vous n’avez pas besoin du contenu, écrivez sur un disque rapide et supprimez toute résolution de noms avec -nn.
7. **Vous ne voyez que votre propre trafic sur un réseau commuté.** Un commutateur n’envoie à chaque port que le trafic qui lui est destiné. Le mode promiscuité n’y change rien. Configurez un miroir de port (SPAN) sur le commutateur, ou capturez sur le serveur concerné.
8. **Des erreurs « bad cksum » sur les paquets sortants.** C’est presque toujours un artefact : la carte réseau calcule la somme de contrôle après la capture (déchargement matériel). Ignorez-les, ou ajoutez -K pour ne pas les vérifier.
9. **Des paquets de plusieurs dizaines de kilo-octets, plus grands que le MTU.** La segmentation est différée à la carte réseau (GSO ou TSO), donc tcpdump voit un paquet agrégé avant son découpage. Le trafic réel reste conforme au MTU sur le câble.
10. **La sortie reste vide dans un pipe vers grep ou awk.** Le tampon de sortie n’est pas vidé. Ajoutez -l à tcpdump et –line-buffered à grep.
11. **Avec -G et -W, la capture s’arrête toute seule.** C’est le comportement documenté : à la limite de fichiers, tcpdump quitte. Pour un anneau infini, utilisez -C avec -W, ou relancez via systemd (étape 13).

Si le problème persiste, vérifiez la version avec tcpdump –version. Une libpcap plus ancienne que la 1.10.5 peut manquer de correctifs, et la 4.99.7 exige au moins cette version pour passer tous ses tests.

## Conseils avancés et cadre d’usage responsable

Quelques réglages distinguent un usage correct d’un usage maîtrisé. Commencez par le moment de la capture : lancez-la avant de reproduire un problème, pas après, car les incidents intermittents disparaissent rarement sur commande. Ajoutez ensuite des horodatages à la précision de la nanoseconde avec –time-stamp-precision=nano quand vous corrélez avec des journaux applicatifs précis.

- **Filtrer par direction.** L’option -Q in ou -Q out sépare l’entrant du sortant sur Linux, utile pour comprendre qui initie une connexion.
- **Utiliser le mode immédiat.** –immediate-mode désactive la mise en tampon de libpcap et réduit la latence d’affichage, au prix d’un peu plus de charge processeur.
- **Limiter la capture à l’essentiel.** Un filtre qui exclut les gros transferts (par exemple les sauvegardes) évite de remplir l’anneau en quelques minutes.
- **Dépasser les 1 Gbit/s.** Sur un lien chargé, privilégiez -s 128, un tampon généreux et un disque NVMe. Si les pertes persistent, un outil de capture dédié au noyau ou à une carte spécialisée prend le relais.
- **Comprendre le lien avec eBPF.** tcpdump et libpcap utilisent le BPF classique pour le filtrage, alors que l’écosystème eBPF moderne sert à l’observabilité, au réseau et à la sécurité dans le noyau. Les deux partagent un ancêtre commun, mais ne se remplacent pas. La [documentation du noyau Linux](https://www.kernel.org/doc/html/latest/) détaille le sujet.

Pour la suite d’une investigation, extrayez les fichiers transférés depuis Wireshark, puis étudiez les binaires suspects dans un laboratoire isolé. Notre tutoriel sur [Ghidra 12.2](https://tech-insider.org/fr/ghidra-12-2-analyser-binaire-suspect-laboratoire-2026/) montre comment mettre en place ce laboratoire.

Reste la question du droit. Une capture réseau intercepte des communications, et elle peut contenir des données personnelles. Ne l’activez que sur des réseaux que vous administrez ou avec un accord écrit du responsable. Limitez le périmètre au strict nécessaire, notez l’objectif et la durée, restreignez l’accès aux fichiers et détruisez-les une fois l’analyse terminée. Si vous opérez en entreprise, faites valider la démarche par votre délégué à la protection des données avant de lancer une capture permanente.

## FAQ : tcpdump en 8 questions

**Qu’est-ce que tcpdump exactement ?**

tcpdump est un programme en ligne de commande qui capture et affiche les paquets circulant sur une interface réseau. Il s’appuie sur la bibliothèque libpcap, maintenue par The Tcpdump Group. Les deux sont gratuits et open source, sans offre payante associée. La version stable au 5 novembre 2026 est la 4.99.7.

**Quelle différence entre tcpdump et Wireshark ?**

Le premier fonctionne en terminal, se glisse partout et convient aux serveurs sans écran. Le second offre une interface graphique, des dissecteurs de protocoles détaillés et des statistiques. Beaucoup d’analystes capturent avec tcpdump puis ouvrent le fichier pcap dans Wireshark.

**Peut-on utiliser tcpdump sans être root ?**

Oui, en attribuant les capacités CAP_NET_RAW et CAP_NET_ADMIN au binaire avec setcap, ou à un service systemd avec AmbientCapabilities. Réservez l’accès à un groupe restreint, car ces capacités permettent de lire tout le trafic de la machine.

**Comment capturer du trafic HTTPS lisible ?**

tcpdump ne déchiffre pas TLS. Il vous donne les métadonnées (adresses, ports, volumes, nom du serveur dans le ClientHello). Pour lire le contenu, exportez les clés de session depuis le client et chargez-les dans Wireshark, ou utilisez un proxy d’interception sur une application que vous contrôlez.

**Combien d’espace disque faut-il prévoir ?**

Cela dépend du débit et de la taille de capture par paquet. Fixez une borne à l’avance avec -C et -W : leur produit donne le plafond d’occupation. Dans l’exemple du service, 20 fichiers de 100 Mo plafonnent l’anneau à environ 2 Go.

**Comment éviter les paquets perdus ?**

Surveillez la ligne packets dropped by kernel à la fermeture. Si elle n’est pas nulle, augmentez le tampon avec -B, resserrez le filtre, réduisez la taille de capture avec -s et désactivez la résolution de noms avec -nn.

**Capturer le trafic d’un réseau est-il légal ?**

Seulement dans un cadre autorisé : vos propres réseaux ou ceux d’un client qui vous a donné un accord écrit. Une capture peut contenir des données personnelles, donc limitez le périmètre et la durée, protégez les fichiers et supprimez-les après l’analyse. En cas de doute, consultez votre responsable juridique ou votre délégué à la protection des données.

**Existe-t-il une version 5 de tcpdump ?**

Pas en version publiée. La page de manuel du dépôt mentionne une version de développement nommée 5.0.0-PRE-GIT, mais la dernière version stable reste la 4.99.7. Aucune date de sortie n’est annoncée.

## Tendances

1. [Frigos Piratés en France : 50°C, Au Moins Six Enseignes Visées [2026]](https://tech-insider.org/fr/piratage-frigos-france-pourquoi-hackers-supermarches-2026/)
2. [Configurer HashiCorp Vault : Secrets en 13 Étapes [2026]](https://tech-insider.org/fr/configurer-hashicorp-vault-secrets-2026/)
3. [Aircrack-ng : Auditer son Wi-Fi en 13 Étapes [2026]](https://tech-insider.org/fr/aircrack-ng-auditer-wifi-2026/)
4. [Émulateur Switch 2 : NxEmu en 13 Étapes [2026]](https://tech-insider.org/fr/emulateur-switch-2-nxemu-2026/)
5. [ChatGPT crée des GIF animés : Images 2.6 [2026]](https://tech-insider.org/fr/chatgpt-gifs-animes-images-2-6-openai-2026/)

![Nadia Dubois](https://tech-insider.org/wp-content/uploads/2026/03/ti-author-nadia.jpg)

#### [Nadia Dubois](https://tech-insider.org/fr/author/nadia-dubois/)

AI & Innovation Editor

Nadia Dubois est rédactrice IA & Innovation chez Tech Insider, où elle suit l'évolution rapide de l'intelligence artificielle. Elle a précédemment couvert l'IA et les startups pour La Tribune et contribué à la couverture européenne du MIT Technology Review. Nadia est spécialisée dans l'IA générative, la régulation de l'IA et l'intersection entre technologie et politique industrielle européenne. Elle est diplômée de Sciences Po Paris en linguistique computationnelle et journalisme.

[Voir tous les articles](https://tech-insider.org/fr/author/nadia-dubois/)