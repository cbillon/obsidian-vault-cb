---
link: https://wiki.bodaine.fr/debug/diagnostiquer-erreur-502-504-bad-gateway-serveur-web/#verification
byline: Nicolas BODAINE
site: Wiki Tech — NicoBOD
excerpt: Wiki technique personnel — systèmes, réseaux, cloud, cybersécurité, IA,
  automatisation, cours et travaux pratiques
slurped: 2026-11-04T08:05
title: Diagnostiquer une erreur 502/504 Bad Gateway sur un serveur web — Wiki
  Tech — NicoBOD
---

[apache](https://wiki.bodaine.fr/tags/#tag:apache) [debug](https://wiki.bodaine.fr/tags/#tag:debug) [nginx](https://wiki.bodaine.fr/tags/#tag:nginx) [reseau](https://wiki.bodaine.fr/tags/#tag:reseau) [web](https://wiki.bodaine.fr/tags/#tag:web)

[](https://github.com/NicoBOD/wiki-tech/edit/main/docs/debug/diagnostiquer-erreur-502-504-bad-gateway-serveur-web.md "Editer cette page")[](https://github.com/NicoBOD/wiki-tech/raw/main/docs/debug/diagnostiquer-erreur-502-504-bad-gateway-serveur-web.md "Consulter la source de cette page")

Résumé

Comprendre et résoudre les erreurs HTTP 502 (Bad Gateway) et 504 (Gateway Timeout), très fréquentes lors de l'utilisation de proxys inverses comme Nginx ou HAProxy.

|Propriété|Valeur|
|---|---|
|Difficulté|Débutant|
|OS / Environnement|Linux, Nginx, Apache, Proxy|
|Dernière mise à jour|2026-06-23|

## Contexte[¶](https://wiki.bodaine.fr/debug/diagnostiquer-erreur-502-504-bad-gateway-serveur-web/#contexte "Permanent link")

Lorsque vous hébergez des applications web, vous utilisez souvent un serveur "frontal" (reverse proxy) comme Nginx ou HAProxy qui redirige le trafic vers une application en arrière-plan (Node.js, PHP-FPM, Gunicorn, Tomcat, etc.).

Si le lien entre le frontal et l'application casse, vous obtenez généralement l'une de ces deux erreurs : - **502 Bad Gateway** : Le proxy a pu contacter l'application, mais il a reçu une réponse invalide ou inattendue, ou bien la connexion a été refusée (service éteint). - **504 Gateway Timeout** : Le proxy a contacté l'application, mais n'a pas reçu de réponse dans le temps imparti (l'application est bloquée ou surchargée).

## Problème[¶](https://wiki.bodaine.fr/debug/diagnostiquer-erreur-502-504-bad-gateway-serveur-web/#probleme "Permanent link")

L'utilisateur se connecte au site web et voit s'afficher une page d'erreur blanche de son navigateur ou une page générée par Nginx mentionnant "502 Bad Gateway" ou "504 Gateway Timeout".

Message d'erreur Nginx

`[](https://wiki.bodaine.fr/debug/diagnostiquer-erreur-502-504-bad-gateway-serveur-web/#__codelineno-0-1)502 Bad Gateway [](https://wiki.bodaine.fr/debug/diagnostiquer-erreur-502-504-bad-gateway-serveur-web/#__codelineno-0-2)nginx/1.18.0 (Ubuntu)`

## Procédure de Diagnostic[¶](https://wiki.bodaine.fr/debug/diagnostiquer-erreur-502-504-bad-gateway-serveur-web/#procedure-de-diagnostic "Permanent link")

### Étape 1 : Vérifier le statut du service backend[¶](https://wiki.bodaine.fr/debug/diagnostiquer-erreur-502-504-bad-gateway-serveur-web/#etape-1-verifier-le-statut-du-service-backend "Permanent link")

Dans 90% des cas d'une erreur 502, le service backend (PHP-FPM, Node, Python, etc.) est tout simplement arrêté, a crashé, ou est en redémarrage en boucle.

Vérifiez le statut du service sous-jacent. Par exemple pour `php8.1-fpm` :

`[](https://wiki.bodaine.fr/debug/diagnostiquer-erreur-502-504-bad-gateway-serveur-web/#__codelineno-1-1)sudo systemctl status php8.1-fpm`

Si le service est en erreur, relancez-le :

`[](https://wiki.bodaine.fr/debug/diagnostiquer-erreur-502-504-bad-gateway-serveur-web/#__codelineno-2-1)sudo systemctl restart php8.1-fpm`

### Étape 2 : Analyser les journaux du proxy (Nginx/Apache)[¶](https://wiki.bodaine.fr/debug/diagnostiquer-erreur-502-504-bad-gateway-serveur-web/#etape-2-analyser-les-journaux-du-proxy-nginxapache "Permanent link")

Si le service semble actif, le serveur proxy détient la réponse exacte dans ses logs d'erreur. Pour Nginx, les logs sont généralement dans `/var/log/nginx/error.log`.

`[](https://wiki.bodaine.fr/debug/diagnostiquer-erreur-502-504-bad-gateway-serveur-web/#__codelineno-3-1)sudo tail -n 20 /var/log/nginx/error.log`

Exemple de log révélateur (Connexion refusée)

`[](https://wiki.bodaine.fr/debug/diagnostiquer-erreur-502-504-bad-gateway-serveur-web/#__codelineno-4-1)connect() failed (111: Connection refused) while connecting to upstream`

_Signification : Nginx tente de contacter l'application sur un port, mais personne ne l'écoute. Le backend est éteint ou écoute sur un autre port._

### Étape 3 : Vérifier les ports en écoute[¶](https://wiki.bodaine.fr/debug/diagnostiquer-erreur-502-504-bad-gateway-serveur-web/#etape-3-verifier-les-ports-en-ecoute "Permanent link")

Le proxy est configuré pour joindre le backend sur une certaine adresse (ex: `127.0.0.1:8080` ou un socket UNIX `/var/run/php.sock`).

Vérifiez si l'application écoute bien là où le proxy la cherche :

`[](https://wiki.bodaine.fr/debug/diagnostiquer-erreur-502-504-bad-gateway-serveur-web/#__codelineno-5-1)sudo ss -tulpn | grep 8080`

_(Si rien ne s'affiche, c'est que l'application ne s'est pas lancée correctement sur ce port)._

### Étape 4 : Diagnostiquer les lenteurs (Erreur 504)[¶](https://wiki.bodaine.fr/debug/diagnostiquer-erreur-502-504-bad-gateway-serveur-web/#etape-4-diagnostiquer-les-lenteurs-erreur-504 "Permanent link")

Si le problème est une **504 Gateway Timeout**, le backend est vivant mais trop lent. Cela peut être causé par : - Une base de données surchargée (requête très longue). - Un appel à une API externe distante qui ne répond pas. - Une boucle infinie dans le code de l'application.

Regardez cette fois-ci les logs de votre application ou de la base de données. Vous pouvez également augmenter temporairement le timeout côté Nginx dans votre configuration si c'est un traitement normal long :

`[](https://wiki.bodaine.fr/debug/diagnostiquer-erreur-502-504-bad-gateway-serveur-web/#__codelineno-6-1)# Dans le bloc location [](https://wiki.bodaine.fr/debug/diagnostiquer-erreur-502-504-bad-gateway-serveur-web/#__codelineno-6-2)proxy_read_timeout 300; [](https://wiki.bodaine.fr/debug/diagnostiquer-erreur-502-504-bad-gateway-serveur-web/#__codelineno-6-3)proxy_connect_timeout 300; [](https://wiki.bodaine.fr/debug/diagnostiquer-erreur-502-504-bad-gateway-serveur-web/#__codelineno-6-4)proxy_send_timeout 300;`

N'oubliez pas de recharger Nginx après modification :

`[](https://wiki.bodaine.fr/debug/diagnostiquer-erreur-502-504-bad-gateway-serveur-web/#__codelineno-7-1)sudo systemctl reload nginx`

## Aide-mémoire[¶](https://wiki.bodaine.fr/debug/diagnostiquer-erreur-502-504-bad-gateway-serveur-web/#aide-memoire "Permanent link")

|Commande / Action|Description|
|---|---|
|`systemctl status <service>`|Vérifier si l'application backend tourne|
|`tail -f /var/log/nginx/error.log`|Suivre en direct les erreurs du reverse proxy|
|`ss -tulpn`|Lister les ports d'écoute locaux et les applications associées|
|`journalctl -u <service> -e`|Voir les derniers logs d'erreur du service backend|

## Vérification[¶](https://wiki.bodaine.fr/debug/diagnostiquer-erreur-502-504-bad-gateway-serveur-web/#verification "Permanent link")

Pour vérifier qu'une erreur 502/504 est résolue : 1. Lancez une requête vers votre serveur en utilisant `curl` :

`[](https://wiki.bodaine.fr/debug/diagnostiquer-erreur-502-504-bad-gateway-serveur-web/#__codelineno-8-1)curl -I https://votresite.com`

Résultat attendu

Vous devez voir un code de statut HTTP `200 OK` (ou `301/302` pour une redirection) et non plus `502` ou `504`.

`[](https://wiki.bodaine.fr/debug/diagnostiquer-erreur-502-504-bad-gateway-serveur-web/#__codelineno-9-1)HTTP/2 200  [](https://wiki.bodaine.fr/debug/diagnostiquer-erreur-502-504-bad-gateway-serveur-web/#__codelineno-9-2)server: nginx [](https://wiki.bodaine.fr/debug/diagnostiquer-erreur-502-504-bad-gateway-serveur-web/#__codelineno-9-3)content-type: text/html; charset=UTF-8`

## Ressources[¶](https://wiki.bodaine.fr/debug/diagnostiquer-erreur-502-504-bad-gateway-serveur-web/#ressources "Permanent link")

- [Documentation Nginx - Proxy](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/) — Guide officiel sur le reverse proxy Nginx.
- [MDN Web Docs - 502 Bad Gateway](https://developer.mozilla.org/fr/docs/Web/HTTP/Status/502) — Explication de la spécification HTTP.
- [MDN Web Docs - 504 Gateway Timeout](https://developer.mozilla.org/fr/docs/Web/HTTP/Status/504) — Explication de la spécification HTTP.