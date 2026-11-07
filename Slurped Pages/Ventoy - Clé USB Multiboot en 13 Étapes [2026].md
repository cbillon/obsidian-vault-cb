---
link: https://tech-insider.org/fr/ventoy-cle-usb-multiboot-secure-boot-persistance-2026/
byline: Nadia Dubois
site: Tech Insider
date: 2026-11-03T16:53
excerpt: "Ventoy 1.1.18 : créez une clé USB multiboot avec Windows 11 et Linux,
  Secure Boot et persistance, en 13 étapes et 60 minutes."
slurped: 2026-11-03T17:51
title: "Ventoy : Clé USB Multiboot en 13 Étapes [2026]"
---

3 November 2026

24 min de lecture

Une seule clé USB, une dizaine de systèmes prêts à démarrer : Ventoy tient cette promesse depuis 2020, et la version 1.1.18, publiée le 9 octobre 2026, ajoute un support expérimental des images de récupération SteamOS, [selon 9to5Linux](https://9to5linux.com/ventoy-1-1-18-adds-experimental-support-for-steamos-recovery-images). Ce tutoriel détaille 13 étapes, en environ 60 minutes, pour fabriquer une clé multiboot qui lance Windows 11, Ubuntu et des outils de secours depuis un menu unique.

1. [Ventoy en novembre 2026 : version 1.1.18 et nouveautés](https://tech-insider.org/fr/ventoy-cle-usb-multiboot-secure-boot-persistance-2026/#toc-0)
2. [Prérequis : versions, matériel et espace disque](https://tech-insider.org/fr/ventoy-cle-usb-multiboot-secure-boot-persistance-2026/#toc-1)
3. [Phase 1 : préparer le support (étapes 1 à 3)](https://tech-insider.org/fr/ventoy-cle-usb-multiboot-secure-boot-persistance-2026/#toc-2)

1. [Étape 1 : choisir une clé fiable (5 min)](https://tech-insider.org/fr/ventoy-cle-usb-multiboot-secure-boot-persistance-2026/#toc-3)
2. [Étape 2 : sauvegarder et identifier la clé (5 min)](https://tech-insider.org/fr/ventoy-cle-usb-multiboot-secure-boot-persistance-2026/#toc-4)
3. [Étape 3 : télécharger Ventoy et vérifier l’archive (5 min)](https://tech-insider.org/fr/ventoy-cle-usb-multiboot-secure-boot-persistance-2026/#toc-5)

5. [Phase 2 : installer Ventoy sur la clé (étapes 4 à 6)](https://tech-insider.org/fr/ventoy-cle-usb-multiboot-secure-boot-persistance-2026/#toc-6)

1. [Étape 4 : lancer Ventoy2Disk (5 min)](https://tech-insider.org/fr/ventoy-cle-usb-multiboot-secure-boot-persistance-2026/#toc-7)
2. [Étape 5 : régler Secure Boot, MBR ou GPT et l’espace réservé (5 min)](https://tech-insider.org/fr/ventoy-cle-usb-multiboot-secure-boot-persistance-2026/#toc-8)
3. [Étape 6 : installer Ventoy (5 min)](https://tech-insider.org/fr/ventoy-cle-usb-multiboot-secure-boot-persistance-2026/#toc-9)

7. [Phase 3 : remplir la clé d’images ISO (étapes 7 et 8)](https://tech-insider.org/fr/ventoy-cle-usb-multiboot-secure-boot-persistance-2026/#toc-10)

1. [Étape 7 : organiser les dossiers et copier les ISO (10 min)](https://tech-insider.org/fr/ventoy-cle-usb-multiboot-secure-boot-persistance-2026/#toc-11)
2. [Étape 8 : vérifier l’intégrité des ISO sur la clé (5 min)](https://tech-insider.org/fr/ventoy-cle-usb-multiboot-secure-boot-persistance-2026/#toc-12)

9. [Phase 4 : Secure Boot, persistance et menus (étapes 9 à 11)](https://tech-insider.org/fr/ventoy-cle-usb-multiboot-secure-boot-persistance-2026/#toc-13)

1. [Étape 9 : premier démarrage et inscription de la clé Secure Boot (10 min)](https://tech-insider.org/fr/ventoy-cle-usb-multiboot-secure-boot-persistance-2026/#toc-14)
2. [Étape 10 : activer la persistance sous Linux (10 min)](https://tech-insider.org/fr/ventoy-cle-usb-multiboot-secure-boot-persistance-2026/#toc-15)
3. [Étape 11 : configurer le menu avec ventoy.json (10 min)](https://tech-insider.org/fr/ventoy-cle-usb-multiboot-secure-boot-persistance-2026/#toc-16)

11. [Phase 5 : tester et mettre à jour sans tout perdre (étapes 12 et 13)](https://tech-insider.org/fr/ventoy-cle-usb-multiboot-secure-boot-persistance-2026/#toc-17)

1. [Étape 12 : tester dans une machine virtuelle puis sur un vrai PC (10 min)](https://tech-insider.org/fr/ventoy-cle-usb-multiboot-secure-boot-persistance-2026/#toc-18)
2. [Étape 13 : mettre à jour Ventoy sans effacer les ISO (5 min)](https://tech-insider.org/fr/ventoy-cle-usb-multiboot-secure-boot-persistance-2026/#toc-19)

13. [Résultats attendus : à quoi ressemble une clé réussie](https://tech-insider.org/fr/ventoy-cle-usb-multiboot-secure-boot-persistance-2026/#toc-20)
14. [Pièges courants à éviter avec Ventoy](https://tech-insider.org/fr/ventoy-cle-usb-multiboot-secure-boot-persistance-2026/#toc-21)
15. [Dépannage : 10 problèmes et leurs solutions](https://tech-insider.org/fr/ventoy-cle-usb-multiboot-secure-boot-persistance-2026/#toc-22)
16. [Astuces avancées pour aller plus loin](https://tech-insider.org/fr/ventoy-cle-usb-multiboot-secure-boot-persistance-2026/#toc-23)
17. [Projet complet : une clé de dépannage prête à l’emploi](https://tech-insider.org/fr/ventoy-cle-usb-multiboot-secure-boot-persistance-2026/#toc-24)
18. [Ventoy, Rufus ou iVentoy : quel outil choisir](https://tech-insider.org/fr/ventoy-cle-usb-multiboot-secure-boot-persistance-2026/#toc-25)
19. [Sécurité et confiance : ce qu’il faut savoir](https://tech-insider.org/fr/ventoy-cle-usb-multiboot-secure-boot-persistance-2026/#toc-26)
20. [FAQ : questions fréquentes sur Ventoy](https://tech-insider.org/fr/ventoy-cle-usb-multiboot-secure-boot-persistance-2026/#toc-27)

1. [Related Coverage](https://tech-insider.org/fr/ventoy-cle-usb-multiboot-secure-boot-persistance-2026/#toc-28)

Le principe change tout par rapport à la gravure classique. Vous installez Ventoy une seule fois sur le support, puis vous copiez les fichiers ISO comme de simples documents. Au démarrage, un menu liste les images et lance celle que vous choisissez. Fini le reformatage à chaque nouvel ISO, fini la clé dédiée par système.

Si vous ne voulez qu’un seul Windows 11 sur une clé, [notre tutoriel Rufus pour Windows 11](https://tech-insider.org/fr/rufus-cle-usb-bootable-windows-11-2026/) reste plus rapide. Dès que vous jonglez entre plusieurs images, Ventoy fait gagner un temps précieux. Techniciens, fans de Linux et bricoleurs de PC y trouvent leur compte.

Google · Sources préférées

Ne manquez aucune actu tech sur Google

Ajoutez Tech Insider une seule fois dans l'app Google pour retrouver nos articles dans vos suggestions.

[Ajouter](https://www.google.com/preferences/source?hl=fr&q=https%3A%2F%2Ftech-insider.org%2Ffr%2F)

## Ventoy en novembre 2026 : version 1.1.18 et nouveautés

Ventoy est un outil open source qui transforme une clé USB ou un disque externe en support de démarrage multiple. Le projet reste activement maintenu au 3 novembre 2026, et la version stable la plus récente confirmée est la 1.1.18 du 9 octobre 2026. Aucune version postérieure n’est confirmée à ce jour. Le logiciel est gratuit, et aucune édition payante de Ventoy lui-même n’apparaît dans nos sources.

Une confusion revient souvent : les éditions Free et Pro concernent iVentoy, un produit distinct qui installe des systèmes par le réseau (PXE). Ventoy, lui, démarre depuis un support USB ou un disque local. Nous y reviendrons dans la section de comparaison.

Le rythme de publication a été soutenu depuis l’été. Le tableau ci-dessous résume les versions qui comptent pour un lecteur qui crée une clé aujourd’hui.

|Version|Date|Changement principal|
|---|---|---|
|1.1.14|Non communiqué|Nouvelle autorité de certification Secure Boot, option VTOY_SECURE_BOOT_POLICY dans le plugin Global Control|
|1.1.15 et 1.1.16|25 juin 2026|Correctifs de démarrage avec Secure Boot désactivé sur d’anciens firmwares UEFI|
|1.1.17|24 juillet 2026|Optimisation du processus Secure Boot, correctifs de démarrage selon les distributions|
|1.1.18|9 octobre 2026|Images de récupération SteamOS (expérimental), persistance Ubuntu Desktop corrigée, vérification Secure Boot Windows/WinPE corrigée, ISO Syslinux personnalisées, Fedora 45 bêta et Grml 2026.09|

Une réserve mérite votre attention avant de commencer. Des utilisateurs signalent que les versions 1.1.14 à 1.1.18 peuvent rester bloquées au choix du périphérique USB sur certains Mac lorsque le support Secure Boot de Ventoy est actif. Il s’agit de remontées d’utilisateurs, pas d’une panne confirmée sur tous les Mac.

Autre point à retenir : depuis la 1.1.14, Ventoy utilise une nouvelle autorité de certification pour Secure Boot. Concrètement, vous devez inscrire la nouvelle clé au premier démarrage sur les machines qui l’exigent. L’étape 9 vous guide pas à pas.

## Prérequis : versions, matériel et espace disque

Rassemblez le matériel et les fichiers avant de toucher à la clé. Le tableau suivant liste ce qu’il faut, avec les versions actuelles au 3 novembre 2026.

|Élément|Valeur recommandée|Remarque|
|---|---|---|
|Ventoy|1.1.18 (9 octobre 2026)|Archive Windows (zip) ou Linux (tar.gz) sur la page des versions du projet|
|PC de préparation|Windows 10 ou 11, ou Linux avec bash|Ventoy2Disk existe en versions X64, ARM et ARM64 sous Windows|
|Clé USB|32 Go minimum, USB 3.x|Conseil de la rédaction : plus la clé est rapide, plus les menus et installations vont vite|
|Firmware cible|UEFI x86_64 avec Secure Boot, ou BIOS Legacy|IA32 UEFI, ARM64 UEFI et LoongArch64 UEFI sont aussi pris en charge|
|ISO Windows 11|Image officielle de Microsoft|Téléchargez-la depuis le site de l’éditeur|
|ISO Linux|Ubuntu 26.04.1 LTS ou Ubuntu 26.10|26.10 est sortie le 15 octobre 2026 et reçoit des mises à jour jusqu’en juillet 2027|
|Outils de secours|Clonezilla, SystemRescue ou équivalent|Choisissez ceux dont vous avez réellement besoin|
|Droits|Administrateur ou sudo|Ventoy écrit directement sur le disque|

Prévoyez aussi du temps pour les téléchargements. Les images ISO pèsent de quelques Go à plusieurs Go chacune, et un lien lent allonge la durée annoncée de 60 minutes. Ventoy accepte les fichiers de plus de 4 Go, ce que son site officiel met en avant, donc la taille d’une ISO Windows ne pose aucun problème.

Dernier prérequis, et pas le moindre : une sauvegarde. La première installation de Ventoy efface tout le contenu de la clé ciblée. Une erreur de lecteur à cette étape coûte cher, comme vous le verrez dans la section des pièges.

## Phase 1 : préparer le support (étapes 1 à 3)

### Étape 1 : choisir une clé fiable (5 min)

Privilégiez une clé de marque connue, en USB 3.x, d’au moins 32 Go. Les modèles très bon marché vendus sur les places de marché affichent parfois une capacité gonflée : ils acceptent les écritures puis corrompent les données. Un test de capacité réelle avant l’installation évite de découvrir le défaut au milieu d’une réinstallation de Windows.

Un SSD externe fait aussi un excellent support Ventoy, et il démarre bien plus vite qu’une clé d’entrée de gamme. Si vous hésitez entre une clé et un disque, pensez à l’usage : une clé se glisse dans une poche, un SSD stocke des dizaines d’ISO.

### Étape 2 : sauvegarder et identifier la clé (5 min)

Copiez le contenu actuel de la clé sur votre disque. Si une partition a une structure inhabituelle, un outil comme [DiskGenius](https://tech-insider.org/fr/diskgenius-partitions-ssd-recuperation-windows-2026/) aide à lire les partitions et à récupérer des fichiers avant l’effacement.

Repérez ensuite l’identifiant exact du support. Sous Windows, PowerShell liste les disques USB avec leur taille. Comparez la taille affichée avec celle de votre clé.

```
Get-Disk | Where-Object BusType -eq 'USB' | Format-Table Number, FriendlyName, Size, PartitionStyle
```

Sous Linux, la commande lsblk joue le même rôle. Notez le nom du périphérique (par exemple sdb) et jamais celui d’une partition (sdb1).

```
lsblk -o NAME,SIZE,MODEL,TRAN,MOUNTPOINT
```

### Étape 3 : télécharger Ventoy et vérifier l’archive (5 min)

Téléchargez l’archive uniquement depuis la page des versions officielle du projet sur GitHub. Prenez le zip pour Windows ou le tar.gz pour Linux, en version 1.1.18. Les noms suivent le modèle ventoy-1.1.18-windows.zip et ventoy-1.1.18-linux.tar.gz. Comparez ensuite l’empreinte SHA-256 avec celle publiée avec la version.

```
# Windows (PowerShell)
Get-FileHash .\ventoy-1.1.18-windows.zip -Algorithm SHA256

# Linux
sha256sum ventoy-1.1.18-linux.tar.gz
tar -xzf ventoy-1.1.18-linux.tar.gz
cd ventoy-1.1.18
```

Si les empreintes diffèrent, supprimez l’archive et recommencez. Un logiciel qui écrit au niveau du disque ne tolère aucun doute sur son origine.

## Phase 2 : installer Ventoy sur la clé (étapes 4 à 6)

### Étape 4 : lancer Ventoy2Disk (5 min)

Sous Windows, extrayez l’archive dans un dossier de travail, puis lancez Ventoy2Disk.exe en administrateur. Le projet fournit aussi des variantes ARM et ARM64 de l’exécutable depuis la version 1.0.58, utiles sur un PC Windows équipé d’une puce ARM. La fenêtre affiche la version de Ventoy livrée dans l’archive et la version déjà présente sur la clé, si elle existe.

Choisissez votre clé dans la liste déroulante Device. Vérifiez deux fois la capacité affichée. Si la liste est vide ou incomplète, cochez l’option qui affiche tous les périphériques dans le menu Option. Cette case sert aussi aux disques USB externes reconnus comme des disques fixes.

### Étape 5 : régler Secure Boot, MBR ou GPT et l’espace réservé (5 min)

Ouvrez le menu Option avant de cliquer sur Install. Trois réglages comptent.

- **Secure Boot Support** : cochez-le si vos PC cibles utilisent Secure Boot, ce qui est la norme sur les machines récentes sous Windows 11. Sur certains Mac, des utilisateurs rapportent un blocage avec ce réglage en version 1.1.14 ou ultérieure, donc décochez-le pour une clé destinée à un Mac.
- **Partition Style** : MBR convient aux BIOS Legacy et à la plupart des UEFI. GPT cible les machines purement UEFI. En cas de doute, gardez MBR, qui démarre sur les deux types de firmware.
- **Partition Configuration** : permet de réserver de l’espace libre à la fin de la clé, par exemple pour stocker des données dans un autre format que celui de la partition principale.

Le système de fichiers de la grande partition mérite aussi une décision. Le tableau suivant compare les choix usuels.

|Format|Fichier maximal|Compatibilité|Usage conseillé|
|---|---|---|---|
|exFAT (par défaut)|Très grand|Windows, macOS, Linux récents|Cas général, ISO Windows 11 incluses|
|NTFS|Très grand|Windows natif, Linux avec pilote|Clé utilisée surtout sous Windows|
|FAT32|4 Go environ|Quasi universelle, anciens firmwares compris|Vieux PC, images de moins de 4 Go|
|ext4|Très grand|Linux uniquement|Clé réservée aux distributions Linux|

Le journal officiel mentionne aussi un support expérimental de btrfs, à réserver aux curieux. L’outil Windows sait par ailleurs formater en FAT32 des disques de plus de 32 Go, ce que l’explorateur de fichiers refuse de faire. Gardez exFAT sauf raison précise : c’est le meilleur compromis entre taille de fichier et compatibilité.

### Étape 6 : installer Ventoy (5 min)

Cliquez sur Install, puis confirmez les deux avertissements : le premier rappelle que toutes les données seront perdues, le second demande une seconde validation. Quelques secondes plus tard, un message confirme la réussite. Ventoy crée deux partitions : une grande partition de données, étiquetée Ventoy, et une petite partition EFI de 32 Mo, étiquetée VTOYEFI, qui contient le chargeur.

Sous Linux, le script Ventoy2Disk.sh fait le même travail en ligne de commande. Démontez d’abord les partitions de la clé, puis lancez l’installation avec les options choisies à l’étape 5.

```
sudo umount /dev/sdb1
sudo sh Ventoy2Disk.sh -i -s -g /dev/sdb
```

Ici, -i installe, -s active le support Secure Boot et -g choisit GPT. Retirez -g pour obtenir du MBR. Lancez la commande avec l’option d’aide pour vérifier la liste complète des paramètres de votre version. La sortie ressemble à l’exemple ci-dessous, donné à titre indicatif.

```
**********************************************
      Ventoy: 1.1.18  x86_64
      longpanda [email protected]
      https://www.ventoy.net
**********************************************

Disk : /dev/sdb
Model: SanDisk Ultra (scsi)
Size : 57 GB
Style: MBR

Attention:
You will install Ventoy to /dev/sdb.
All the data on the disk /dev/sdb will be lost!!!

Continue? (y/n) y

Install Ventoy to /dev/sdb successfully finished.
```

## Phase 3 : remplir la clé d’images ISO (étapes 7 et 8)

### Étape 7 : organiser les dossiers et copier les ISO (10 min)

Ouvrez la grande partition Ventoy dans l’explorateur. Ventoy parcourt tous les dossiers à la recherche de fichiers ISO, WIM, IMG, VHD et EFI, donc vous pouvez les ranger comme bon vous semble. Une arborescence simple évite pourtant de se perdre avec quinze images : un dossier par famille, un dossier pour la configuration et un dossier pour les fichiers de persistance.

```
Ventoy/
  ISO/
    windows/
    linux/
    outils/
  persistence/
  ventoy/
    ventoy.json
```

Copiez ensuite vos images. Côté contenu, un trio fonctionne bien pour une clé de dépannage : l’ISO officielle de Windows 11 pour réinstaller, une distribution Linux pour tester ou réparer, et un outil de clonage ou de secours. Si vous hésitez entre deux distributions, [notre comparatif Linux Mint contre Ubuntu](https://tech-insider.org/fr/linux-mint-vs-ubuntu-2026/) aide à trancher selon la mémoire vive et le temps de démarrage.

Pour une distribution à support long, visez Ubuntu 26.04.1 LTS, dont le support standard court jusqu’en mai 2031 d’après la liste des versions d’Ubuntu. Pour la dernière nouveauté, prenez Ubuntu 26.10, sortie le 15 octobre 2026, avec des mises à jour jusqu’en juillet 2027. Le détail des échéances figure dans [la liste officielle des versions d’Ubuntu](https://ubuntu.com/project/docs/release-team/list-of-releases/).

Ventoy peut aussi servir à tester des systèmes moins courants. Les amateurs d’Android sur PC peuvent y glisser l’image d’un système comme celui de [PrimeOS en dual-boot](https://tech-insider.org/fr/primeos-android-x86-dual-boot-pc-2026/) pour l’essayer en mode live avant de partitionner leur disque.

```
# Linux : copie avec progression, puis vidage des tampons
rsync -ah --progress ~/Telechargements/*.iso /media/$USER/Ventoy/ISO/linux/
sync
```

Ne retirez jamais la clé avant la fin de la commande sync ou avant l’éjection propre dans Windows. Une copie interrompue produit une ISO tronquée, et vous ne le saurez qu’au moment du démarrage.

### Étape 8 : vérifier l’intégrité des ISO sur la clé (5 min)

Comparez l’empreinte SHA-256 de chaque ISO copiée avec celle publiée par l’éditeur. Cette étape paraît fastidieuse, et pourtant elle règle la moitié des pannes de démarrage mystérieuses. Une image corrompue lors du téléchargement ou de la copie se comporte exactement comme un bug de Ventoy.

```
# Windows
Get-ChildItem E:\ISO -Recurse -Filter *.iso | Get-FileHash -Algorithm SHA256

# Linux
find /media/$USER/Ventoy/ISO -name '*.iso' -exec sha256sum {} +
```

Gardez les empreintes dans un fichier texte à la racine de la clé. Quand une machine refuse de démarrer une image, vous saurez en une minute si le fichier est en cause.

Pensez aussi à votre budget de stockage avant de remplir la clé. Une image Windows 11 occupe plusieurs Go, une distribution Linux de bureau aussi, et les outils de secours restent plus légers. Avec une clé de 32 Go, quatre ou cinq images suffisent déjà à saturer l’espace, surtout si vous ajoutez un fichier de persistance de 4 Go. Une clé de 64 Go ou plus offre une marge confortable et vous laisse de la place pour des documents.

Triez enfin vos images par usage plutôt que par curiosité. Une clé qui contient vingt distributions rarement utilisées devient difficile à lire dans le menu, et chaque image ajoute une empreinte à vérifier. Gardez les trois ou quatre systèmes dont vous avez vraiment besoin, et créez une deuxième clé pour les expériences. Les clés ne coûtent pas cher, votre temps oui.

## Phase 4 : Secure Boot, persistance et menus (étapes 9 à 11)

### Étape 9 : premier démarrage et inscription de la clé Secure Boot (10 min)

Branchez la clé sur le PC cible, redémarrez et ouvrez le menu de démarrage du firmware. La touche dépend du fabricant (souvent F12, F11, Échap ou F8). Choisissez la clé en mode UEFI. Sur une machine où Secure Boot est actif, un écran bleu d’un gestionnaire de clés (MOK Manager) peut s’afficher au premier passage.

C’est normal : la nouvelle autorité de certification introduite avec la 1.1.14 n’est pas encore connue de la machine. Suivez la procédure d’inscription.

1. Appuyez sur une touche pour entrer dans le gestionnaire de clés.
2. Choisissez l’option qui inscrit une clé depuis le disque (Enroll key from disk).
3. Ouvrez la partition VTOYEFI et sélectionnez le fichier de certificat ENROLL_THIS_KEY_IN_MOKMANAGER.cer.
4. Validez l’inscription, puis redémarrez la machine.

Les libellés exacts varient selon la version du gestionnaire. Une fois la clé inscrite, la clé Ventoy démarre normalement sur cette machine, sans nouvelle manipulation. L’inscription se fait donc une fois par PC, pas une fois par ISO.

Autre option : désactiver Secure Boot dans le firmware le temps d’une intervention. Cette solution marche partout, mais elle affaiblit la protection de la machine. Réactivez le réglage ensuite. Pour les amateurs de consoles portables sous Windows, le choix d’un système se discute aussi dans [notre comparatif SteamOS contre Windows 11](https://tech-insider.org/fr/steamos-vs-windows-11-handheld-2026/), car Ventoy accepte désormais, à titre expérimental, des images de récupération SteamOS.

### Étape 10 : activer la persistance sous Linux (10 min)

Un système live perd normalement tout à l’extinction. La persistance conserve fichiers, réglages et logiciels installés dans un fichier image stocké sur la clé. Ventoy la prend en charge via un plugin décrit sur [la page officielle du plugin de persistance](https://www.ventoy.net/en/plugin_persistence.html). La 1.1.18 corrige d’ailleurs un échec intermittent de la persistance sur Ubuntu Desktop, un bon argument pour être à jour.

Le script CreatePersistentImg.sh, livré dans l’archive Linux, crée le fichier de persistance. Pour la famille Ubuntu, l’étiquette attendue est casper-rw. Consultez la page officielle pour les autres familles, car chaque distribution impose son étiquette.

```
cd ventoy-1.1.18
sudo sh CreatePersistentImg.sh -s 4096 -l casper-rw -o ubuntu-2604.dat
cp ubuntu-2604.dat /media/$USER/Ventoy/persistence/
```

Ce fichier de 4 096 Mo laisse de la place pour quelques logiciels et vos documents. Il reste lié à une ISO précise, que la prochaine étape déclare dans la configuration.

### Étape 11 : configurer le menu avec ventoy.json (10 min)

Le fichier ventoy/ventoy.json, à la racine de la partition de données, personnalise le comportement de Ventoy. Créez-le avec un éditeur de texte brut et respectez la syntaxe JSON à la virgule près. Voici une configuration de départ : elle limite la recherche au dossier ISO, fixe un délai d’attente, passe le menu en vue arborescente, ignore les fichiers parasites de macOS, associe la persistance à une ISO Ubuntu et renomme l’entrée Windows.

```
{
  "control": [
    { "VTOY_DEFAULT_SEARCH_ROOT": "/ISO" },
    { "VTOY_MENU_TIMEOUT": "20" },
    { "VTOY_DEFAULT_MENU_MODE": "1" },
    { "VTOY_TREE_VIEW_MENU_STYLE": "1" },
    { "VTOY_FILT_DOT_UNDERSCORE_FILE": "1" }
  ],
  "persistence": [
    {
      "image": "/ISO/linux/ubuntu-26.04.1-desktop-amd64.iso",
      "backend": "/persistence/ubuntu-2604.dat"
    }
  ],
  "menu_alias": [
    {
      "image": "/ISO/windows/Win11_FR_x64.iso",
      "alias": "Installer Windows 11"
    }
  ]
}
```

Adaptez les noms de fichiers aux vôtres, majuscules comprises. Une faute dans le chemin et l’entrée n’apparaît pas. Si vous préférez une interface graphique, l’outil VentoyPlugson génère le fichier depuis un navigateur. Pensez à valider le JSON avant de copier le fichier sur la clé.

```
python3 -m json.tool /media/$USER/Ventoy/ventoy/ventoy.json
```

## Phase 5 : tester et mettre à jour sans tout perdre (étapes 12 et 13)

### Étape 12 : tester dans une machine virtuelle puis sur un vrai PC (10 min)

Avant de partir en dépannage, vérifiez que la clé démarre. Sous Linux, QEMU lit la clé comme un disque brut. Le test confirme que le menu s’affiche et que les ISO se lancent. Il ne remplace pas un essai sur du vrai matériel avec Secure Boot actif.

```
sudo qemu-system-x86_64 -enable-kvm -m 4096 \
  -bios /usr/share/ovmf/OVMF.fd \
  -drive file=/dev/sdb,format=raw,readonly=on
```

Le chemin du firmware OVMF change selon les distributions. Sur le vrai PC, sélectionnez une ISO avec les flèches, puis appuyez sur Entrée. Ventoy propose alors plusieurs modes d’amorçage : normal, wimboot, grub2 et memdisk. Le mode normal convient dans la grande majorité des cas. Essayez grub2 quand une image refuse de démarrer, et memdisk pour de petites images.

Dans le menu, les touches de fonction ouvrent l’aide et les modes d’affichage. Appuyez sur F1 pour lire l’aide intégrée avant d’explorer les autres raccourcis.

### Étape 13 : mettre à jour Ventoy sans effacer les ISO (5 min)

Quand une nouvelle version sort, ne réinstallez pas la clé. Lancez Ventoy2Disk.exe, vérifiez que la version de la clé est plus ancienne que celle de l’archive, puis cliquez sur Update. Le bouton Install reste réservé à la première installation, car il efface tout. Les images et les dossiers existants restent en place pendant une mise à jour. Une sauvegarde reste néanmoins recommandée.

```
sudo sh Ventoy2Disk.sh -u /dev/sdb
```

Dernier point : après une mise à jour qui change la chaîne de confiance, comme celle de la 1.1.14, une machine déjà configurée peut redemander l’inscription de la clé. Gardez donc le certificat sous la main.

## Résultats attendus : à quoi ressemble une clé réussie

Une fois les 13 étapes terminées, la clé montre deux partitions. Voici un exemple de sortie de lsblk, donné à titre indicatif.

```
NAME   SIZE MODEL        TRAN MOUNTPOINT
sdb   57,8G SanDisk Ultra usb
├─sdb1 57,7G                  /media/vous/Ventoy
└─sdb2   32M                  /media/vous/VTOYEFI
```

Au démarrage, le menu liste vos images avec les alias définis dans ventoy.json. En vue arborescente, les dossiers windows, linux et outils apparaissent comme des branches. Une sélection suivie de Entrée ouvre le choix du mode d’amorçage, puis l’image se charge. Une installation Windows 11 ou une session Ubuntu live démarre alors comme depuis une clé gravée sur mesure.

Vérifiez enfin trois points : l’ISO Windows lance bien l’assistant d’installation, la session Ubuntu conserve un fichier créé avant un redémarrage grâce à la persistance, et le menu apparaît sans écran bleu après l’inscription de la clé. Si les trois tests passent, votre clé est prête.

Comptez environ une heure pour l’ensemble du parcours si vos ISO sont déjà téléchargées, et deux heures dans le cas contraire. L’installation de Ventoy elle-même ne prend que quelques secondes. Le gros du temps part dans la copie des images, qui dépend du débit de la clé en écriture. Une clé USB 3.x correcte avale une ISO de plusieurs Go en quelques minutes, alors qu’un modèle d’entrée de gamme peut mettre un quart d’heure.

Les usages concrets se révèlent vite. Un PC qui ne démarre plus ? Vous lancez un Linux live, vous montez le disque et vous récupérez les documents. Un portable à réinstaller ? Vous choisissez l’image Windows 11 dans le menu et vous suivez l’assistant. Un disque à cloner avant un changement de SSD ? L’outil de clonage est déjà sur la clé, sans nouvelle gravure. Cette polyvalence explique pourquoi tant de techniciens gardent une clé Ventoy dans leur sacoche.

Gardez un réflexe d’hygiène : notez sur une étiquette la date de la dernière vérification de la clé. Une clé laissée au fond d’un tiroir pendant un an contient des images périmées, parfois des versions de Windows ou de Linux qui ne reçoivent plus de correctifs de sécurité. Rafraîchissez les ISO deux fois par an, et mettez Ventoy à jour dans la foulée.

## Pièges courants à éviter avec Ventoy

La plupart des échecs viennent de gestes simples. Passez cette liste en revue avant de blâmer l’outil.

- **Choisir le mauvais disque.** Ventoy efface sans négocier. Comparez toujours la capacité affichée et débranchez les autres disques USB pendant l’installation.
- **Accepter la proposition de formatage de Windows.** Windows propose parfois de formater la petite partition VTOYEFI ou la partition de données. Refusez, sinon vous détruisez le chargeur ou vos images.
- **Oublier l’inscription de la clé Secure Boot.** Un écran bleu au premier démarrage n’est pas une panne. Il réclame l’étape 9.
- **Négliger les empreintes.** Une ISO corrompue donne des symptômes absurdes. L’étape 8 évite des heures de recherche.
- **Réinstaller au lieu de mettre à jour.** Le bouton Install efface tout. Pour une nouvelle version, utilisez Update.
- **Garder des données sensibles sur la partition ouverte.** La partition de données se lit comme un disque ordinaire. Si la clé contient des documents privés, chiffrez-les à part, par exemple avec [BitLocker sur Windows 11](https://tech-insider.org/fr/activer-bitlocker-windows-11-chiffrer-disque-2026/) pour un disque interne ou un conteneur dédié.
- **Déconnecter la clé en pleine copie.** Une ISO tronquée ne démarre pas. Utilisez toujours l’éjection propre.

## Dépannage : 10 problèmes et leurs solutions

1. **Écran bleu à chaque démarrage.** La clé Secure Boot n’est pas inscrite, ou l’inscription a échoué. Refaites l’étape 9 en choisissant le certificat dans VTOYEFI, ou désactivez Secure Boot temporairement.
2. **Un Mac reste bloqué au choix du périphérique USB.** Le problème est signalé sur les versions 1.1.14 à 1.1.18 avec Secure Boot actif. Un contournement rapporté dans un ticket GitHub consiste à recréer la clé sans le support Secure Boot. Ce n’est pas un correctif officiel confirmé.
3. **Clonezilla ne démarre pas en mode GRUB2.** Une régression de la 1.1.18 touche ce cas avec Secure Boot désactivé. Essayez le mode normal ou suivez le suivi du projet pour la version corrigée.
4. **Une ISO n’apparaît pas dans le menu.** Vérifiez l’extension, le dossier (la clé VTOY_DEFAULT_SEARCH_ROOT limite la recherche) et l’orthographe du chemin dans ventoy.json.
5. **Windows signale un pilote manquant pendant l’installation.** Changez de port USB. Un port USB 2.0 ou un autre contrôleur règle souvent le problème sur les machines anciennes.
6. **La persistance échoue sous Ubuntu.** Passez à la version 1.1.18, qui corrige un échec intermittent, puis contrôlez l’étiquette du fichier (casper-rw) et le chemin dans la section persistence.
7. **Message indiquant qu’aucun fichier de démarrage UEFI n’existe.** L’image ne prend pas en charge l’UEFI x64. Prenez une version 64 bits ou démarrez en mode Legacy.
8. **La clé n’apparaît pas dans le menu de démarrage.** Essayez un autre port, activez la prise en charge USB au démarrage dans le firmware et testez les modes UEFI et Legacy.
9. **Ventoy2Disk affiche une erreur de disque occupé.** Fermez les fenêtres de l’explorateur, suspendez l’antivirus quelques minutes et relancez en administrateur.
10. **Une image de récupération SteamOS échoue.** Le support reste expérimental depuis la 1.1.18. Les sources consultées ne confirment ni la compatibilité avec tous les modes ni la persistance pour SteamOS.

Si aucune piste ne marche, testez la même ISO dans une machine virtuelle. Si elle démarre là-bas, le coupable est le firmware du PC, pas la clé.

Adoptez une méthode de diagnostic simple quand un problème survient. Première question : le menu Ventoy s’affiche-t-il ? Si non, le problème vient du firmware, de Secure Boot ou de l’installation de Ventoy. Si oui, le chargeur fonctionne et le souci touche l’image ou le mode d’amorçage. Deuxième question : l’empreinte de l’ISO est-elle correcte ? Troisième question : le même fichier démarre-t-il dans une machine virtuelle ? Ces trois tests isolent la cause en cinq minutes.

Pensez enfin à consulter les tickets ouverts du projet avant de perdre une heure. Plusieurs problèmes évoqués ici, comme le blocage sur certains Mac ou la régression de Clonezilla, apparaissent dans les rapports des utilisateurs. Un correctif de développement existe parfois bien avant la version stable suivante.

## Astuces avancées pour aller plus loin

Une fois la base en place, Ventoy offre de quoi automatiser vos installations. Le plugin d’installation automatique associe un fichier de réponses à une ISO. Pour Windows, il s’agit d’un fichier de réponses classique, pour Linux d’un fichier de type kickstart ou preseed. L’installation tourne alors sans clic. Le plugin d’injection ajoute des fichiers dans l’image au démarrage sans toucher à l’ISO d’origine.

La politique Secure Boot se règle aussi avec l’option VTOY_SECURE_BOOT_POLICY, apparue dans le plugin Global Control avec la 1.1.14. Consultez la documentation avant de l’utiliser, car une mauvaise valeur durcit ou assouplit la vérification de façon inattendue. L’option VTOY_LINUX_REMOUNT, elle, aide certaines distributions à retrouver la partition de la clé après le démarrage.

Le projet fournit aussi vtoyboot, qui prépare un disque virtuel contenant un système déjà installé pour le lancer depuis la clé. Cela permet de transporter un Windows ou un Linux complet dans un fichier VHD. Sous Windows, la ligne de commande est prise en charge depuis la version 1.0.86, pratique pour des scripts de déploiement.

Pour les déploiements répétitifs, séparez vos clés par rôle. Une clé Windows contient les images d’installation et les fichiers de réponses, une clé Linux porte les distributions avec leur persistance, et une clé de secours embarque uniquement des outils légers. Cette séparation limite les erreurs de sélection dans le menu, réduit les temps d’attente et facilite la mise à jour d’un seul rôle sans toucher aux autres.

Dernier conseil : documentez la configuration. Un simple fichier texte à la racine de la clé, qui liste les versions de Ventoy, les ISO présentes et la date de la dernière vérification, vous évitera de redécouvrir l’ensemble après six mois. Le jour où un collègue empruntera la clé, il comprendra tout de suite ce qu’elle contient.

Pour un parc de machines, le débat entre Windows et Linux se pose vite : [notre analyse Windows contre Linux](https://tech-insider.org/fr/windows-vs-linux-2026/) chiffre les écarts de coûts et de performances. Une clé Ventoy bien garnie facilite ensuite la bascule, puisqu’elle porte les deux mondes dans la même poche.

Enfin, protégez la clé par un mot de passe sur certaines entrées avec le plugin dédié, tenez un fichier de versions à la racine et rangez vos empreintes à côté des images. Ces petits gestes transforment un fourre-tout en outil professionnel.

## Projet complet : une clé de dépannage prête à l’emploi

Rassemblons les étapes dans un projet réutilisable. L’objectif : une clé qui contient Windows 11, Ubuntu avec persistance et un outil de secours, avec des copies vérifiées. Le projet repose sur trois fichiers : un script de copie, la configuration ventoy.json de l’étape 11 et un fichier d’empreintes.

Le premier script, pour Linux, valide les empreintes dans le dossier source, classe les images par famille puis copie chacune sur la clé. Il s’arrête à la première erreur grâce à set -e.

```
#!/usr/bin/env bash
set -euo pipefail

CLE="${1:?Usage: $0 /point/de/montage/Ventoy [dossier-source]}"
SRC="${2:-$HOME/iso-a-copier}"

mkdir -p "$CLE/ISO/linux" "$CLE/ISO/windows" "$CLE/ISO/outils" "$CLE/ventoy" "$CLE/persistence"

cd "$SRC"
sha256sum -c SHA256SUMS

for f in *.iso
do
  if [[ "$f" == Win* ]]
  then
    dest="$CLE/ISO/windows"
  elif [[ "$f" == ubuntu-* || "$f" == linuxmint-* || "$f" == debian-* || "$f" == fedora-* ]]
  then
    dest="$CLE/ISO/linux"
  else
    dest="$CLE/ISO/outils"
  fi
  rsync -ah --progress "$f" "$dest/"
done

sync
(cd "$CLE" && find ISO -name '*.iso' -exec sha256sum {} +) > "$CLE/ISO/SHA256SUMS.cle"
echo "Termine : $(find "$CLE/ISO" -name '*.iso' | wc -l) images copiees."
```

Avant de lancer le script, placez vos ISO et un fichier SHA256SUMS dans le dossier source. Enregistrez le script sous le nom prepare-ventoy.sh, rendez-le exécutable avec chmod +x, puis appelez-le avec le point de montage de la clé.

```
chmod +x prepare-ventoy.sh
./prepare-ventoy.sh /media/$USER/Ventoy ~/iso-a-copier
```

La version Windows suit la même logique avec PowerShell. Elle copie chaque image, recalcule l’empreinte de la source et de la copie, puis signale toute différence.

```
param(
  [Parameter(Mandatory)][string]$Lecteur,
  [string]$Source = "$HOME\Downloads\iso"
)

foreach ($d in 'ISO\windows', 'ISO\linux', 'ISO\outils', 'ventoy', 'persistence') {
  New-Item -ItemType Directory -Force -Path (Join-Path $Lecteur $d) | Out-Null
}

Get-ChildItem $Source -Filter *.iso | ForEach-Object {
  if ($_.Name -like 'Win*') { $dest = 'ISO\windows' }
  elseif ($_.Name -match 'ubuntu|mint|debian|fedora') { $dest = 'ISO\linux' }
  else { $dest = 'ISO\outils' }

  $cible = Join-Path $Lecteur $dest
  Copy-Item $_.FullName $cible -Force

  $a = (Get-FileHash $_.FullName -Algorithm SHA256).Hash
  $b = (Get-FileHash (Join-Path $cible $_.Name) -Algorithm SHA256).Hash

  if ($a -ne $b) { Write-Error "Copie corrompue : $($_.Name)" }
  else { Write-Host "OK  $($_.Name)" }
}
```

Lancez-le avec la lettre de la clé, par exemple .\prepare-ventoy.ps1 -Lecteur E:. Si vous voyez OK devant chaque image, la clé est cohérente. Copiez ensuite ventoy.json dans le dossier ventoy, ajoutez le fichier de persistance dans le dossier persistence, et testez le démarrage comme à l’étape 12.

Ce projet tient en deux commandes une fois les images téléchargées. Il reste facile à faire évoluer : un nouveau nom d’ISO se range tout seul dans le bon dossier, et le fichier d’empreintes garde une trace de ce que la clé contient.

## Ventoy, Rufus ou iVentoy : quel outil choisir

Ces trois outils répondent à des besoins voisins sans se remplacer. Rufus grave une image par clé, avec des options propres à Windows. Ventoy héberge plusieurs images sur le même support. iVentoy, du même auteur que Ventoy, démarre des machines par le réseau. Selon la fiche de [selfhost.directory](https://selfhost.directory/project/iventoy), iVentoy Free est limité à 20 clients simultanés et à un usage non commercial, et l’édition Pro est affichée à 79 dollars, payés une fois par version majeure. La dernière version Free répertoriée est la 1.0.49, du 30 octobre 2026.

|Critère|Ventoy 1.1.18|Rufus|iVentoy|
|---|---|---|---|
|Principe|Plusieurs ISO sur une clé|Une image gravée par clé|Démarrage par le réseau (PXE)|
|Prix|Gratuit, open source|Gratuit|Free et Pro (79 $ selon selfhost.directory)|
|Ajout d’une image|Copier le fichier|Regraver la clé|Déposer l’image sur le serveur|
|Secure Boot|Oui, avec inscription de clé|Selon l’image|UEFI x86_64 avec Secure Boot|
|Persistance Linux|Oui, par plugin|Selon l’image|Non applicable|
|Idéal pour|Dépannage, tests, bricolage|Un Windows 11 sur mesure|Déploiement en parc|

Notre recommandation : une clé Ventoy pour l’atelier, Rufus pour une installation unique et personnalisée de Windows 11, iVentoy dès que vous installez plus de quelques machines à la suite.

## Sécurité et confiance : ce qu’il faut savoir

Ventoy se présente comme un projet 100 % open source, et son code est public. Comme pour tout outil qui touche au démarrage, la prudence s’impose. Le chargeur s’exécute avant le système d’exploitation, donc une copie piégée aurait un pouvoir énorme. Les bonnes pratiques tiennent en quatre gestes.

- Téléchargez Ventoy uniquement depuis les pages officielles du projet.
- Comparez l’empreinte de l’archive avant de l’exécuter.
- Inscrivez la clé Secure Boot seulement sur vos propres machines.
- Gardez la clé sous contrôle physique, car elle démarre n’importe quel système sur n’importe quel PC.

Gardez aussi en tête que la compatibilité n’est pas universelle. Aucune source ne confirme un fonctionnement garanti avec tous les firmwares, toutes les ISO et toutes les politiques Secure Boot. Testez votre clé sur vos machines avant d’en dépendre un jour d’urgence.

## FAQ : questions fréquentes sur Ventoy

**Ventoy est-il gratuit ?** Oui, Ventoy est un logiciel open source gratuit. Aucune édition payante de Ventoy n’est confirmée au 3 novembre 2026. Les éditions Free et Pro existent pour iVentoy, un produit distinct.

**Quelle est la dernière version de Ventoy ?** La version 1.1.18, publiée le 9 octobre 2026. Elle ajoute le support expérimental des images de récupération SteamOS et corrige la persistance sous Ubuntu Desktop ainsi que la vérification Secure Boot de Windows et WinPE.

**Peut-on installer Windows 11 depuis Ventoy ?** Oui. Copiez l’ISO officielle de Windows 11 sur la clé, démarrez sur la clé, choisissez l’image et lancez l’assistant d’installation. Si un pilote manque, changez de port USB.

**Ventoy fonctionne-t-il avec Secure Boot ?** Oui, sur UEFI x86_64. Depuis la 1.1.14, une nouvelle autorité de certification impose d’inscrire la clé au premier démarrage sur les machines concernées. Certains Mac posent problème avec ce réglage.

**Comment mettre à jour Ventoy sans perdre mes ISO ?** Utilisez le bouton Update de Ventoy2Disk, ou l’option -u du script Linux. Le bouton Install efface tout. Faites une sauvegarde par précaution.

**Combien d’ISO tient une clé Ventoy ?** La limite pratique est la capacité de la clé. Aucun plafond de nombre d’images n’apparaît dans nos sources, et le site officiel indique que les fichiers de plus de 4 Go sont acceptés.

**Puis-je encore stocker des fichiers sur la clé ?** Oui. La grande partition se comporte comme une clé ordinaire, et vous pouvez y ranger des documents à côté des ISO. Gardez toutefois les données sensibles ailleurs, car rien ne les protège.

**Ventoy remplace-t-il Rufus ?** Pas tout à fait. Ventoy excelle quand vous gérez plusieurs images, Rufus quand vous préparez un seul support Windows sur mesure. Beaucoup d’utilisateurs gardent les deux.

## Tendances

1. [DLSS 5 sur Jeux Sélectionnés : 13 Étapes, 45 Min [2026]](https://tech-insider.org/fr/activer-dlss-5-tout-jeu-pc-2026/)
2. [One UI 10 : Samsung Viserait le Galaxy Z Fold 9 [2026]](https://tech-insider.org/fr/one-ui-10-samsung-galaxy-z-fold-9-2026/)
3. [CrystalDiskInfo : Santé SSD en 12 Étapes, 30 Min [2026]](https://tech-insider.org/fr/crystaldiskinfo-tutoriel-2026/)
4. [Émulateur Switch 2 : NxEmu en 13 Étapes [2026]](https://tech-insider.org/fr/emulateur-switch-2-nxemu-2026/)
5. [Apple Intelligence en Chine : Qwen dès le 4 nov. [2026]](https://tech-insider.org/fr/apple-intelligence-chine-qwen-alibaba-ios-27-3-2026/)

![Nadia Dubois](https://tech-insider.org/wp-content/uploads/2026/03/ti-author-nadia.jpg)

#### [Nadia Dubois](https://tech-insider.org/fr/author/nadia-dubois/)

AI & Innovation Editor

Nadia Dubois est rédactrice IA & Innovation chez Tech Insider, où elle suit l'évolution rapide de l'intelligence artificielle. Elle a précédemment couvert l'IA et les startups pour La Tribune et contribué à la couverture européenne du MIT Technology Review. Nadia est spécialisée dans l'IA générative, la régulation de l'IA et l'intersection entre technologie et politique industrielle européenne. Elle est diplômée de Sciences Po Paris en linguistique computationnelle et journalisme.

[Voir tous les articles](https://tech-insider.org/fr/author/nadia-dubois/)