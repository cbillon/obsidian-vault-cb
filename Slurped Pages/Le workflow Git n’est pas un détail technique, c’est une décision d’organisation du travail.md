---
link: https://numeolab.fr/blog/workflow-git-organisation-du-travail/
byline: Mathurin Bourgouin
site: Numeolab
date: 2026-11-19T13:06
excerpt: Git flow ou trunk-based ? Choisir un workflow Git, c'est organiser le
  travail. Loi de Conway, DevEx et une méthode en six étapes pour décider.
slurped: 2026-11-23T15:54
title: Le workflow Git n’est pas un détail technique, c’est une décision
  d’organisation du travail
---

En janvier 2010, Vincent Driessen publie sur son blog « A successful Git branching model ». Le modèle qu’il y décrit, avec ses branches `develop`, `feature`, `release` et `hotfix`, devient Git flow. Dix ans plus tard, en mars 2020, il ajoute en tête de l’article une note de réflexion. Il y constate que son modèle est devenu si populaire qu’on l’a traité comme une norme, voire comme un dogme, et précise que Git flow ne convient pas aux équipes qui pratiquent le déploiement continu, notamment pour les applications web, auxquelles il recommande un workflow beaucoup plus simple comme GitHub flow. Il n’existe pas de solution miracle, conclut-il : chacun doit tenir compte de son contexte et décider par lui-même (voir source 1).

Il est rare qu’un auteur prenne la peine de dire que son modèle a été mal utilisé. Pendant des années, des équipes ont pourtant adopté Git flow comme « le » bon workflow, même quand leur contexte n’avait rien à voir avec celui pour lequel il avait été conçu. Aujourd’hui, le balancier repart dans l’autre sens : c’est souvent le trunk-based development qu’on présente comme la bonne réponse, avec un argument de poids, puisque DORA l’associe à de meilleures performances de livraison (voir source 2).

L’idée reçue, elle, n’a pas bougé. On continue de croire qu’il existe un bon workflow Git et que la question est technique. Cet article défend l’inverse. Un workflow Git décide de choses très concrètes :

- combien de temps un travail reste isolé avant d’être confronté à celui des autres ;
    
- qui attend qui ;
    
- à quel moment la relecture a lieu ;
    
- ce qui est figé, et pour combien de temps.
    

Ce sont des décisions d’organisation du travail, au même titre qu’un rituel d’équipe ou une règle de priorisation. DORA le dit d’ailleurs à sa manière : les feature branches durent souvent des jours, voire des semaines, alors que les branches en trunk-based durent généralement quelques heures. Et quand les approbations prennent des heures ou des jours, les développeurs regroupent leurs changements en gros lots, difficiles à relire (voir source 2). Le workflow façonne les comportements, qui façonnent à leur tour le workflow.

Le postulat de cet article est donc simple : **choisir un workflow Git, c’est organiser le travail de l’équipe.** Il n’existe pas de bon workflow à copier, mais il existe une bonne manière d’en choisir un. On verra d’abord pourquoi le workflow relève de l’organisation, puis comment le juger, avant de proposer une méthode pour le choisir et de l’éprouver sur un cas concret : Conventional Commits.

## Pourquoi le workflow relève de l’organisation

Trois corpus de travaux, d’horizons très différents, convergent vers la même idée : un workflow structure la coordination, ajoute de la charge et s’appuie sur un outil qui n’est pas neutre.

### La loi de Conway : le workflow reflète l’organisation

En avril 1968, Melvin Conway publie dans le magazine _Datamation_ un article qui deviendra célèbre sous le nom de « loi de Conway ». Sa thèse : les organisations qui conçoivent des systèmes sont contraintes de produire des designs qui copient leurs propres structures de communication. Il en tire une conséquence pratique : un effort de conception doit être organisé selon le besoin de communication (voir source 3).

Conway parlait de l’architecture des systèmes, mais un workflow Git est encore plus directement concerné, puisqu’il est lui-même une structure de communication. Une branche dit qui travaille à l’écart de qui, un merge quand deux groupes se coordonnent, une review qui doit parler à qui avant d’intégrer. On peut donc s’attendre à ce qu’une équipe découpée en sous-groupes qui se parlent peu produise des branches longues, qui ne se rejoignent que tard. À l’inverse, imposer des merges quotidiens à des personnes qui n’ont pas les moyens de se coordonner déplace le problème sans le résoudre.

Ce raisonnement trouve un appui empirique dans une étude menée chez Microsoft sur Windows Vista et Windows 7. Le désalignement entre les branches et l’organisation y est plus fortement associé aux défaillances post-livraison que le désalignement entre les branches et l’architecture. L’écart est net sur Vista (R² de 0,543 contre 0,426), plus mince sur Windows 7 (0,321 contre 0,308). Les auteurs précisent surtout que ces défaillances ne viennent pas des branches elles-mêmes, mais de besoins de coordination non satisfaits, d’un mauvais travail d’intégration et de changements propagés tardivement (voir source 4). L’étude est corrélationnelle et ne porte que sur une entreprise. Elle rejoint pourtant le propos de cet article : **ce qui pose problème, ce n’est pas la branche, c’est l’organisation du travail autour d’elle.**

### La charge mentale, ce coût qu’on ne voit pas dans le board

Toute tâche de développement a sa complexité propre, celle du problème à résoudre. L’outillage et les règles qui l’encadrent y ajoutent une charge qui n’aide en rien à le résoudre. Le cadre DevEx, sur lequel on reviendra, fait de cette charge cognitive l’une des trois dimensions de l’expérience développeur (voir source 5).

Un workflow Git relève presque entièrement de cette charge ajoutée. Il faut se souvenir de la branche de départ et de la convention de nommage, savoir s’il faut rebase ou merge, connaître les branches protégées et l’ordre des étapes avant une release. Chaque règle est légère. C’est leur accumulation qui pèse, surtout quand l’attention est déjà prise ailleurs, pendant un incident ou une fin de sprint chargée.

Cette charge se mesure mal. Une cartographie systématique de la recherche sur le sujet a retenu 33 études : la plupart sont des expériences en laboratoire, souvent appuyées sur l’électroencéphalogramme, et aucune ne dépasse 50 participants ni n’a été validée en contexte industriel (voir source 6). On ne mesurera donc pas la charge mentale de son équipe avec un capteur, mais en interrogeant les personnes concernées. C’est ce que propose la méthode plus bas.

### Git est mal conçu du point de vue ergonomique

L’affirmation peut sembler provocante, mais elle est documentée. En 2016, deux chercheurs du MIT sont partis d’une hypothèse : la complexité de Git n’est peut-être pas la conséquence inévitable de sa puissance, mais le signe de défauts dans sa conception (voir source 7). Ils associent chaque concept de l’outil à la finalité qui le motive, puis relèvent les cas où un concept ne remplit pas sa finalité ou entre en conflit avec un autre. Le commit, par exemple, sert à la fois à rendre des changements persistants et à grouper des changements logiquement liés : c’est ce cumul qui oblige à faire des commits artificiels pour sauvegarder un travail en cours. De même, on ne peut pas changer de branche avec des modifications en conflit sans passer par le stash ou par des commits intermédiaires.

Les auteurs ont conçu Gitless, une refonte qui corrige ces défauts. Sur la résolution de conflits, le taux de réussite passe de 54,55 % avec Git à 90,91 % avec Gitless, même si l’échantillon est très restreint et que Gitless n’est qu’un prototype. L’enjeu n’est pas de remplacer Git, mais de savoir où se trouvent ses zones de friction. Un workflow qui multiplie les branches longues et les allers-retours entre elles fait passer l’équipe, plusieurs fois par jour, par les opérations les moins intuitives de l’outil. **Un workflow n’est jamais neutre vis-à-vis de l’ergonomie de l’outil qu’il orchestre.**

Si le workflow est une affaire d’organisation, encore faut-il savoir à quoi juger qu’il fonctionne. Les métriques de livraison sont le premier réflexe, et pas le bon quand on s’en contente.

### Se méfier des métriques DORA utilisées seules

Les quatre métriques DORA (fréquence de déploiement, délai de mise en production, taux d’échec des changements, temps de rétablissement) sont devenues le vocabulaire commun de la performance de livraison. Elles sont utiles, mais trompeuses quand on les utilise seules.

Un article publié par Aviator en dresse une liste détaillée (voir source 8). L’éditeur commercialise des outils de gestion de merge et a donc un intérêt dans le sujet, mais ses critiques tiennent. Les chiffres manquent de contexte : vacances, démarrage lent d’un sprint ou absence d’un code owner peuvent les faire baisser sans que l’équipe y soit pour quelque chose. Les comparaisons entre équipes ont peu de sens : une équipe web qui déploie plus souvent qu’une équipe d’applications mobiles natives n’est pas forcément plus performante. Et les métriques se manipulent : beaucoup de petits changements sans valeur donnent de bons scores, alors qu’un grand chantier fonctionnel peut faire paraître l’équipe moins performante.

Le lien avec Git est direct. La recommandation de DORA en faveur du trunk-based development repose sur des corrélations. Selon ses analyses des données de 2016 et 2017, les équipes qui ont trois branches actives ou moins, fusionnent quotidiennement et n’ont ni code freeze ni phase d’intégration obtiennent de meilleurs résultats en vitesse de livraison, en stabilité et en disponibilité (voir source 2). **Une corrélation n’est pas une prescription.** Une équipe qui passe en trunk-based pour faire monter sa fréquence de déploiement peut obtenir le chiffre sans obtenir ce qu’il était censé refléter. C’est l’erreur commise avec Git flow, répétée avec un autre modèle.

### La bonne boussole : l’expérience développeur (DevEx)

Que regarder, alors ? Le cadre DevEx, publié en 2023 par Abi Noda, Margaret-Anne Storey, Nicole Forsgren et Michaela Greiler, ramène l’expérience développeur à trois dimensions : boucles de feedback, charge cognitive et état de flow (voir source 5). Nicole Forsgren est aussi l’autrice principale d’_Accelerate_ et la chercheuse principale des études d’où viennent les métriques DORA (voir source 9). C’est donc la chercheuse qui a popularisé les métriques de livraison qui propose de regarder aussi l’expérience des développeurs. Le texte cite d’ailleurs un exemple tiré directement du workflow : l’attente de l’approbation des reviewers, qui empêche le développeur d’avancer.

Lu à travers ce cadre, un workflow Git se juge sur trois questions :

- **Boucle de feedback** : combien de temps faut-il pour savoir si mon changement s’intègre avec celui des autres ?
    
- **Charge cognitive** : combien de règles dois-je garder en tête pour livrer un changement ?
    
- **Flow** : à quelle fréquence le workflow m’interrompt-il, avec un conflit, un rebase ou une approbation en attente ?
    

Ces questions font une meilleure boussole qu’une métrique isolée, parce qu’elles s’adressent aux personnes qui vivent le workflow au quotidien.

### Une méthode en six étapes

Une fois posé que le workflow est une décision d’organisation, il faut le traiter comme tel : en partant du terrain, par petites étapes, et en gardant la trace du raisonnement.

1. **Faire l’état des lieux.** Il s’agit de décrire le workflow tel qu’il est pratiqué, pas tel qu’il est documenté. DORA propose quelques indicateurs simples : le nombre de branches actives, le nombre et la durée des code freezes, la fréquence de fusion de chaque branche et le délai d’approbation des revues (voir source 2). On les complète par un échange court avec l’équipe : où perd-on du temps ? Quelle étape redoute-t-on ? Quels changements restent isolés pendant des jours ?
    
2. **Identifier le contexte réel.** La note de Driessen donne le premier critère : Git flow reste pertinent pour les logiciels à versions explicites ou qui doivent supporter plusieurs versions en circulation, mais pas pour une application livrée en continu (voir source 1). La cadence compte aussi : pour une équipe qui livre tous les mois, la fréquence de déploiement sera mécaniquement basse (voir source 8). Compte ensuite la maturité des tests : selon DORA, sans tests automatisés avant commit, le trunk ne reste pas stable. Compte enfin le découpage de l’équipe, que la loi de Conway invite à prendre en compte (voir source 3). La grille proposée plus bas donne un point de départ.
    
3. **Changer les choses progressivement.** On change une variable à la fois : raccourcir la durée de vie des branches avant de supprimer une branche `develop`, alléger la review avant de demander des merges quotidiens, renforcer les tests avant de multiplier les intégrations. Tout changer d’un coup empêche de savoir ce qui a produit l’effet observé.
    
4. **Tester sur un périmètre restreint.** Un repo, une équipe et une durée de quelques sprints fixée à l’avance. Le critère d’arrêt se définit avant de commencer : une hausse des régressions, des délais de review qui s’allongent ou une dégradation nette signalée par l’équipe. Un essai sans date de fin devient une migration de fait, sans que personne l’ait décidée.
    
5. **Mesurer large.** On croise les mesures du système (métriques DORA, délai de review, branches actives) avec des mesures de perception, par exemple les cinq questions proposées plus bas. Puisque la charge cognitive ne se mesure pas aux capteurs en conditions réelles (voir source 6), on la mesure en demandant, et on suit les tendances plutôt que les valeurs brutes (voir source 8).
    
6. **Décider et documenter le contexte.** Écrire « on fait du trunk-based » ne suffit pas : il faut dire pourquoi, avec quelles hypothèses (découpage de l’équipe, couverture de tests, cadence) et ce qui devrait faire rouvrir la question. Le format ADR, proposé par Michael Nygard en 2011, s’y prête parfaitement : un court fichier texte stocké dans le repo, avec le contexte, la décision, un statut et les conséquences. Sans cette trace, explique Nygard, une décision dont on ignore la raison finit soit acceptée aveuglément alors que le contexte a changé, soit modifiée aveuglément au risque de casser ce qu’elle protégeait (voir source 10). Git flow appliqué à des applications web livrées en continu, c’est exactement le premier cas. Un ADR peut aussi garder la trace de ce qu’on a choisi de _ne pas_ faire, une décision qu’on oublie souvent plus vite que les autres.
    

## Deux outils pour démarrer

Je propose ici deux outils construits à partir des sources de cet article. Ce ne sont pas des instruments validés, plutôt des points de départ pour ouvrir la discussion de l’étape 2.

### Une grille de lecture du contexte

Elle donne une tendance, pas un verdict.

|   |   |   |
|---|---|---|
|Contexte|Tendance de workflow|Ce qui doit être vrai avant|
|Logiciel à versions explicites, ou plusieurs versions maintenues en parallèle|Branches de release, type Git flow (voir source 1)|Quelqu’un est responsable des releases et des correctifs sur les anciennes versions|
|Application livrée en continu, une seule version en production|Workflow simple à branches courtes, type GitHub flow (voir source 1)|Un pipeline de déploiement fiable et une revue qui ne bloque pas pendant des jours|
|Équipe qui vise l’intégration continue au sens strict|Trunk-based : trois branches actives au plus, fusion au moins quotidienne (voir source 2)|Des tests automatisés avant commit et une revue rapide, idéalement synchrone (voir source 2)|
|Projet ouvert à des contributeurs occasionnels|Squash au merge, conventions appliquées par les mainteneurs (voir source 11)|Des mainteneurs disponibles pour relire et reformuler|

### Cinq questions à poser à l’équipe

Elles reprennent les trois dimensions DevEx et se posent de façon anonyme, sur une échelle de 1 (pas du tout d’accord) à 5 (tout à fait d’accord), avant l’essai de l’étape 4 puis à sa fin.

1. Après avoir poussé un changement, je sais rapidement s’il s’intègre avec le travail des autres.
    
2. L’attente d’une review bloque rarement mon avancement.
    
3. Je peux suivre notre workflow sans consulter de documentation ni demander à quelqu’un.
    
4. Je sais toujours de quelle branche partir et comment intégrer mon travail.
    
5. Les conflits, rebases et attentes liés au workflow interrompent rarement ma concentration.
    

On peut y ajouter une question ouverte : « Quelle étape du workflow supprimeriez-vous si vous le pouviez ? » Dans une petite équipe, mieux vaut lire les réponses une par une que calculer des moyennes : un seul développeur bloqué en permanence compte plus qu’une moyenne correcte.

## Cas pratique : Conventional Commits et changelog automatique

Pour éprouver la méthode, prenons une convention très répandue et souvent adoptée par imitation : Conventional Commits. Quel gain réel apporte-t-elle, et pour quel coût de discipline ?

### Ce que promet la convention

La spécification impose un format simple, `<type>[scope]: <description>`, et relie les types au versionnage sémantique. `fix` donne une version PATCH et `feat` une version MINOR. Tout changement cassant, signalé par un footer `BREAKING CHANGE:` ou par un `!` après le type, donne une version MAJOR. Les autres types (`docs`, `chore`, `refactor`, `test`…) n’ont aucun effet implicite sur le versionnage.

La spécification revendique cinq bénéfices : générer automatiquement les changelogs, déterminer la montée de version, communiquer la nature des changements, déclencher les processus de build et de publication, et faciliter la contribution grâce à un historique plus structuré (voir source 11).

### Ce que disent les données

Une étude présentée à ICSE 2025 donne un ordre de grandeur. Sur 3 058 projets GitHub populaires, 116 avaient officiellement adopté la convention en 2023, et près de 70 % de leurs commits étaient conformes. Même là où la convention est officielle, près d’un commit sur trois y échappe.

Les difficultés sont surtout sémantiques. Sur 52 problèmes remontés par les développeurs, 30, soit 57,7 %, portent sur la confusion quant au type à utiliser, faute de définitions précises : `refactor`, par exemple, est si large qu’il recouvre `style` et `perf`. Un modèle de classification entraîné spécifiquement atteint 76,50 % d’exactitude sur un jeu équilibré de 2 000 commits, et c’est sur `chore` et `refactor` qu’il se trompe le plus (voir source 12).

Ce score ne mesure pas la capacité d’un développeur à choisir son type de commit : un modèle et une personne qui connaît le changement qu’elle vient de faire ne travaillent pas dans les mêmes conditions. Il donne en revanche un indice clair : certaines catégories sont assez floues pour que même un classifieur entraîné pour cette tâche les confonde. Demander de trancher entre elles à chaque commit, c’est ajouter exactement le genre de charge décrit plus haut.

### Quand ça aide, et quand ça devient un rituel

La méthode pose d’abord une question : qui lit l’historique et le changelog, et pour quoi faire ?

**La convention aide** quand le projet publie des versions que d’autres consomment : une librairie, un package, une API publique. L’automatisation du SemVer et la génération du changelog y rendent un service concret, et la release peut se déclencher sans intervention humaine. C’est le même critère que celui de Driessen pour Git flow : des versions explicites, consommées par d’autres.

**Elle devient un rituel** quand une application est déployée en continu, sans changelog public, et que personne ne lit l’historique par type. Le préfixe est alors choisi un peu au hasard, et un hook qui bloque un commit pour une hésitation entre `chore` et `refactor` interrompt le flow pour produire une information que personne n’exploitera.

Entre les deux, le workflow offre un levier que l’on oublie souvent. Avec un workflow de squash, rappelle la FAQ de la spécification, les mainteneurs peuvent corriger les messages au moment de la fusion, sans alourdir le travail des contributeurs occasionnels (voir source 11). La discipline se déplace alors du commit vers le merge : on peut n’exiger la convention que pour le message de merge vers la branche principale, là où le changelog est généré. Le moment où une règle s’applique fait partie du workflow au même titre que la règle elle-même.

Quant à la granularité, seuls `feat`, `fix` et le marqueur de changement cassant pèsent sur le versionnage. S’en tenir à ces trois-là, appliqués de façon cohérente, réduit les décisions ambiguës et vaut souvent mieux qu’une taxonomie riche appliquée à moitié.

## Les pièges à éviter

- **Copier le workflow d’un autre.** Un workflow répond aux contraintes de l’équipe qui l’a conçu, pas forcément à celles de l’équipe qui l’adopte, même quand il s’agit du modèle le plus populaire du moment.
    
- **Ignorer la structure de l’organisation.** Un workflow qui suppose une coordination quotidienne entre des groupes qui ne travaillent presque jamais ensemble crée plus de frictions qu’il n’en retire (voir source 3).
    
- **Faire de la métrique la cible.** Dès qu’une fréquence de déploiement devient un objectif, on peut l’atteindre en découpant artificiellement le travail. Le chiffre monte, la valeur livrée non, et la comparaison entre équipes n’a plus de sens.
    
- **Outiller avant d’aligner.** Un hook bloquant imposé avant que l’équipe ait compris l’intérêt de la règle produit surtout des contournements.
    
- **Alourdir la review en croyant sécuriser.** Plus d’approbations, c’est plus d’attente, donc des lots plus gros, donc des revues moins efficaces (voir source 2).
    
- **Ne jamais revisiter la décision.** L’équipe grandit, son découpage change, la couverture de tests évolue. Un workflow décidé pour un contexte qui n’existe plus est devenu un dogme.
    

## Conclusion : qui décide du workflow ?

**Un workflow Git est une politique de coordination matérialisée dans un outil.** Il répartit le temps d’attente, la charge mentale et les moments de coordination d’une équipe. Il reflète la façon dont cette équipe est organisée, et il façonne en retour ses habitudes. Le choisir demande donc la même rigueur que n’importe quelle décision d’organisation : un état des lieux, un contexte explicite, des essais limités et une trace écrite.

L’histoire de Git flow montre que le risque ne vient pas d’un mauvais modèle, mais d’un bon modèle appliqué hors de son contexte, et le même risque guette aujourd’hui le trunk-based development. La question n’est donc plus seulement « lequel choisir ? ». Elle devient : qui le choisit, sur quelles observations, et quand le remet-on en cause ? Combien d’équipes sauraient répondre à la troisième ?

---

### Sources :

1. Driessen, _A successful Git branching model_ ([nvie.com](http://nvie.com/), janvier 2010, note de réflexion ajoutée en mars 2020) : l’article fondateur de Git flow et le recul de son auteur dix ans après. [https://nvie.com/posts/a-successful-git-branching-model/](https://nvie.com/posts/a-successful-git-branching-model/)
    
2. DORA, _Trunk-based development_ ([dora.dev](http://dora.dev/), guide des capacités) : définition, objectifs de branches actives, pièges et indicateurs de suivi. [https://dora.dev/capabilities/trunk-based-development/](https://dora.dev/capabilities/trunk-based-development/)
    
3. Conway, _How Do Committees Invent?_ (Datamation, avril 1968) : l’article d’origine de la loi de Conway. [https://www.melconway.com/Home/Committees_Paper.html](https://www.melconway.com/Home/Committees_Paper.html)
    
4. Shihab, Bird, Zimmermann, _The Effect of Branching Strategies on Software Quality_ (ESEM, Microsoft Research, 2012) : le lien entre structure des branches, structure de l’organisation et défaillances, sur Windows Vista et Windows 7. [https://thomas-zimmermann.com/publications/files/shihab-esem-2012.pdf](https://thomas-zimmermann.com/publications/files/shihab-esem-2012.pdf)
    
5. Noda, Storey, Forsgren, Greiler, _DevEx: What Actually Drives Productivity_ (ACM Queue, mars-avril 2023) : le cadre DevEx et ses trois dimensions. [https://queue.acm.org/detail.cfm?id=3595878](https://queue.acm.org/detail.cfm?id=3595878)
    
6. Gonçales, Farias, da Silva, Fessler, _Measuring the Cognitive Load of Software Developers: A Systematic Mapping Study_ (ICPC, 2019) : état de la recherche sur la mesure de la charge cognitive des développeurs. [https://kleinnerfarias.github.io/pdf/articles/icpc-2019.pdf](https://kleinnerfarias.github.io/pdf/articles/icpc-2019.pdf)
    
7. Perez De Rosso, Jackson, _Purposes, Concepts, Misfits, and a Redesign of Git_ (OOPSLA, MIT, 2016) : analyse conceptuelle de la conception de Git et évaluation de Gitless. [https://dspace.mit.edu/bitstream/handle/1721.1/106271/oopsla-preprint.pdf](https://dspace.mit.edu/bitstream/handle/1721.1/106271/oopsla-preprint.pdf)
    
8. Walker, _Everything Wrong With DORA Metrics_ (blog Aviator, janvier 2023) : six limites des métriques DORA utilisées seules. [https://www.aviator.co/blog/everything-wrong-with-dora-metrics/](https://www.aviator.co/blog/everything-wrong-with-dora-metrics/)
    
9. Forsgren, Humble, Kim, _Accelerate: The Science of Lean Software and DevOps_ (IT Revolution, mars 2018) : le livre qui présente quatre ans de recherches menées à partir des rapports State of DevOps. [https://itrevolution.com/product/accelerate/](https://itrevolution.com/product/accelerate/)
    
10. Nygard, _Documenting Architecture Decisions_ (blog Cognitect, novembre 2011) : le billet qui a popularisé les ADR. [https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
    
11. _Conventional Commits 1.0.0_ (spécification officielle) : format, lien avec SemVer et FAQ. [https://www.conventionalcommits.org/en/v1.0.0/](https://www.conventionalcommits.org/en/v1.0.0/)
    
12. Zeng, Zhang, Qiu, Liu, _A First Look at Conventional Commits Classification_ (ICSE, 2025) : adoption de la convention et difficultés de classification. [https://0x404.github.io/assets/pdf/conventional_commit.pdf](https://0x404.github.io/assets/pdf/conventional_commit.pdf)