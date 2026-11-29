---
link: https://korben.info/redirections-bash-qui-sauvent-ta-vie.html
byline: Korben
site: Le site de Korben
date: 2026-02-27T09:53
excerpt: "Les 5 redirections bash essentielles expliquées simplement : >, >>,
  2>, 2>&1, 2>/dev/null. Avec exemples concrets et pièges à éviter."
twitter: https://twitter.com/@korben
slurped: 2026-11-25T16:25
title: Shells Unix - 5 redirections que vous copiez sans comprendre
---

`2>&1`, `>`, `>>`, `2>/dev/null`... Si ces symboles dans votre terminal Linux ou macOS vous font autant flipper qu'un regex, respirez un grand coup ! Quand vous aurez lu cet article, vous verrez qu'en fait c'est super simple à comprendre, et en 5 minutes vous saurez enfin ce que vous copiez-collez depuis des années depuis StackOverflow.

En fait, dans les shells Unix (bash, zsh, etc. - et si vous ne savez pas lequel vous utilisez, voici [comment changer de shell](https://korben.info/comment-changer-de-shell-sous-linux-ou-macos.html)), y'a 3 canaux de base : **stdin** (entrée, numéro 0), **stdout** (sortie normale, numéro 1) et **stderr** (les erreurs, numéro 2). Tout le reste, de `>` à `2>/dev/null`, découle de ces 3 numéros.

## `>` - Écrire dans un fichier (et tout écraser)

```
echo "Salut" > fichier.txt
```

Ça redirige stdout vers `fichier.txt`. Si le fichier existe déjà... c'est mort, il est écrasé sans sommation. Du coup, faites gaffe avec vos logs, une commande mal placée et ce sont des heures de données qui disparaissent.

D'ailleurs, si vous êtes du genre parano (et oui, vous avez raison !), `set -o noclobber` dans votre `.bashrc` empêchera `>` d'écraser un fichier existant lors d'une commande tapée à la main. Pour y arriver, il faudra utiliser `>|` pour forcer.

## `>>` - Ajouter à la suite

```
echo "Ligne 2" >> fichier.txt
```

Même principe que `>`, sauf que ça ajoute à la fin au lieu d'écraser. C'est ce que vous voulez 99% du temps pour des logs (sauf si vous voulez repartir de zéro, là `>` fait le job). Une lettre de différence entre "_tout va bien_" et "_où sont passés mes logs, boudiouuu ???_".

## `2>` - Rediriger les erreurs

```
commande_foireuse 2> erreurs.log
```

Le `2` c'est stderr, en gros (y'a pas d'espace entre le 2 et le `>`, sinon bash croit que 2 est un argument). Tout ce qui sort en erreur finit dans `erreurs.log` au lieu de polluer votre terminal. Perso, je trouve ça super pratique pour garder une trace propre quand vous lancez des scripts via `crontab -e`.

Et `2>>` existe aussi, pour cumuler les erreurs au fil du temps au lieu d'écraser le fichier à chaque exécution.

## `2>&1` - Fusionner erreurs et sortie normale

```
commande > output.log 2>&1
```

Le fameux ! Le `&1` dit à bash "_le 1 c'est un file descriptor, pas un fichier qui s'appelle littéralement 1_". Du coup stderr (2) est redirigé vers le même endroit que stdout (1), ou plutôt vers là où stdout pointe au moment où bash évalue la ligne. Ça va, vous suivez toujours ? ^^

Attention, l'ordre compte ! Bash lit les redirections de gauche à droite. `> output.log 2>&1`, stdout pointe vers le fichier, puis stderr suit... tout va dans le fichier. `2>&1 > output.log`, stderr copie stdout qui pointe ENCORE vers le terminal, puis stdout est redirigé vers le fichier. Résultat, les erreurs restent dans votre terminal. Le piège classique.

Et `&>` fait la même chose en plus court :

```
commande &> output.log
```

`&>` est super pratique, mais spécifique à bash / zsh donc pour la portabilité, préférez quand même `> fichier 2>&1`.

## `2>/dev/null` - Le trou noir

```
find / -name "*.conf" 2>/dev/null
```

`/dev/null`, c'est le trou noir d'Unix. Tout ce que vous envoyez là-dedans disparaît. Super pratique avec `find` qui vous crache 200 "Permission denied" pour un seul résultat utile.

Et si vous voulez TOUT faire disparaître (stdout + stderr) ? Un petit `&>/dev/null` et c'est réglé. Pratique dans vos scripts `/etc/cron.d/` quand vous voulez zéro bruit (bon, j'exagère un chouïa, je sais...).

Si vous aimez les [raccourcis bash](https://korben.info/les-raccourcis-clavier-pour-bash-terminal-linux-et-macos.html), j'ai aussi ce qu'il faut. Et pour ceux qui débutent, [WebTerm](https://korben.info/webterm-apprendre-terminal-navigateur.html) permet de s'entraîner au terminal directement dans le navigateur.

Bref, voilà ce sont juste 5 opérateurs à retenir, et avec ça vous couvrez à peu près tout. Donc la prochaine fois que vous copierez un `2>&1`, au moins vous saurez pourquoi.

[Source d'inspiration](https://stackoverflow.com/questions/818255/what-does-21-mean)