---
link: https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/
byline: Nicolas BODAINE
site: Wiki Tech — NicoBOD
excerpt: Wiki technique personnel — systèmes, réseaux, cloud, cybersécurité, IA,
  automatisation, cours et travaux pratiques
slurped: 2026-11-04T09:06
title: Manipuler et transformer des flux de texte avec sed — Wiki Tech — NicoBOD
---

[bash](https://wiki.bodaine.fr/tags/#tag:bash) [cli](https://wiki.bodaine.fr/tags/#tag:cli) [linux](https://wiki.bodaine.fr/tags/#tag:linux) [scripting](https://wiki.bodaine.fr/tags/#tag:scripting)

[](https://github.com/NicoBOD/wiki-tech/edit/main/docs/astuces/manipuler-transformer-flux-texte-sed.md "Editer cette page")[](https://github.com/NicoBOD/wiki-tech/raw/main/docs/astuces/manipuler-transformer-flux-texte-sed.md "Consulter la source de cette page")

Résumé

`sed` (Stream Editor) est un utilitaire incontournable sous Linux. Il permet de filtrer, transformer et manipuler des flux de texte (fichiers ou sorties de commandes) à la volée. Maîtriser `sed` vous fera gagner un temps précieux dans l'écriture de vos scripts et la manipulation de données.

| Propriété            | Valeur                                  |
| -------------------- | --------------------------------------- |
| Difficulté           | Intermédiaire                           |
| OS / Environnement   | GNU/Linux (Toutes distributions), macOS |
| Dernière mise à jour | 2026-06-24                              |

## Contexte[¶](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#contexte "Permanent link")

Quand on administre des systèmes ou qu'on écrit des scripts Bash, il est très fréquent d'avoir besoin de remplacer une valeur de configuration dans un fichier, de supprimer certaines lignes d'un log ou d'extraire une information précise sans ouvrir le fichier manuellement avec `nano` ou `vim`.

C'est là que `sed` brille : il lit le texte ligne par ligne, applique des instructions (remplacement, suppression, insertion) en utilisant souvent des expressions régulières (Regex), puis affiche le résultat (ou le sauvegarde dans le fichier source).

## Prérequis[¶](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#prerequis "Permanent link")

- Un terminal sous Linux ou macOS.
- Des notions de base sur la ligne de commande (pipes `|`, redirections `>`).
- (Optionnel) Quelques notions d'expressions régulières (Regex).

## Aide-mémoire rapide[¶](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#aide-memoire-rapide "Permanent link")

|Commande|Description|
|---|---|
|`sed 's/A/B/'`|Remplace la première occurrence de A par B sur chaque ligne.|
|`sed 's/A/B/g'`|Remplace **toutes** les occurrences de A par B (`g` = global).|
|`sed -i 's/A/B/g' fichier.txt`|Applique la modification **directement dans le fichier** (`-i`).|
|`sed '3d' fichier.txt`|Supprime la ligne 3.|
|`sed '/motif/d'`|Supprime toutes les lignes contenant "motif".|
|`sed -n '/motif/p'`|Affiche uniquement les lignes contenant "motif" (équivalent basique de `grep`).|

## Procédure pas-à-pas (Lab)[¶](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#procedure-pas-a-pas-lab "Permanent link")

Pour vous entraîner, nous allons d'abord créer un fichier texte de test.

### Étape 1 : Créer l'environnement de test[¶](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#etape-1-creer-lenvironnement-de-test "Permanent link")

Ouvrez votre terminal et générez un fichier de configuration factice :

`[](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#__codelineno-0-1)cat <<EOF > server.conf [](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#__codelineno-0-2)# Fichier de configuration du serveur [](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#__codelineno-0-3)PORT=8080 [](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#__codelineno-0-4)BIND_IP=127.0.0.1 [](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#__codelineno-0-5)ENABLE_LOGS=false [](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#__codelineno-0-6)TIMEOUT=30 [](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#__codelineno-0-7)DEBUG_MODE=false [](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#__codelineno-0-8)EOF`

### Étape 2 : Le remplacement simple (Substitution)[¶](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#etape-2-le-remplacement-simple-substitution "Permanent link")

L'opération la plus courante avec `sed` est la commande `s` (substitution). Sa structure est : `s/motif_recherché/motif_de_remplacement/options`.

Testons un changement du port sans modifier le fichier (la sortie s'affiche juste à l'écran) :

`[](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#__codelineno-1-1)sed 's/8080/443/' server.conf`

Le séparateur `/`

Le caractère `/` est traditionnel, mais s'il est présent dans votre texte (ex: un chemin `/var/log`), vous pouvez utiliser un autre délimiteur, comme `|` ou `#` : `sed 's|/var/log|/opt/log|'`.

### Étape 3 : Remplacement global avec `g`[¶](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#etape-3-remplacement-global-avec-g "Permanent link")

Changeons tous les "false" par "true". Si plusieurs "false" étaient sur la même ligne, un `sed` classique ne changerait que le premier. L'option `g` (global) corrige ça :

`[](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#__codelineno-2-1)sed 's/false/true/g' server.conf`

### Étape 4 : Cibler une ligne spécifique[¶](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#etape-4-cibler-une-ligne-specifique "Permanent link")

Si l'on veut modifier uniquement la ligne contenant "TIMEOUT", on peut ajouter une adresse avant la commande de substitution :

`[](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#__codelineno-3-1)sed '/TIMEOUT/s/30/60/' server.conf`

### Étape 5 : Supprimer des lignes avec `d`[¶](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#etape-5-supprimer-des-lignes-avec-d "Permanent link")

La commande `d` supprime les lignes qui correspondent au motif. Utile pour nettoyer un fichier de ses commentaires :

`[](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#__codelineno-4-1)# Supprime les lignes commençant (^) par un # [](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#__codelineno-4-2)sed '/^#/d' server.conf`

### Étape 6 : Appliquer les modifications au fichier (In-place)[¶](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#etape-6-appliquer-les-modifications-au-fichier-in-place "Permanent link")

Jusqu'à présent, nos commandes ont juste affiché le résultat dans le terminal. Pour **écraser** le fichier d'origine, on utilise l'option `-i` (in-place).

`[](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#__codelineno-5-1)# Activation des logs et du mode debug [](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#__codelineno-5-2)sed -i 's/false/true/g' server.conf`

Attention à l'option `-i`

Faites toujours un test sans `-i` au préalable, ou créez un backup à la volée avec `sed -i.bak 's/A/B/' fichier.txt`. Cela générera un fichier `fichier.txt.bak` avec l'ancien contenu.

## Vérification[¶](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#verification "Permanent link")

Vérifions notre fichier final après modification :

`[](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#__codelineno-6-1)cat server.conf`

Résultat attendu

`[](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#__codelineno-7-1)# Fichier de configuration du serveur [](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#__codelineno-7-2)PORT=8080 [](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#__codelineno-7-3)BIND_IP=127.0.0.1 [](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#__codelineno-7-4)ENABLE_LOGS=true [](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#__codelineno-7-5)TIMEOUT=30 [](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#__codelineno-7-6)DEBUG_MODE=true`

## Ressources[¶](https://wiki.bodaine.fr/astuces/manipuler-transformer-flux-texte-sed/#ressources "Permanent link")

- [Manuel GNU sed (en anglais)](https://www.gnu.org/software/sed/manual/sed.html) — La documentation officielle très complète.
- [Page man de sed (`man sed`)](https://man7.org/linux/man-pages/man1/sed.1.html) — Référence locale sur votre système.