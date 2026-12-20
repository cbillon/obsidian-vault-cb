---
link: https://larlet.fr/
excerpt: Voici l’espace personnel de David Larlet sur le Web.
slurped: 2026-12-16T07:42
title: David Larlet
---

Les robots ont gagné, gloire au palimpseste !

Pendant 22 ans, j’ai publié régulièrement sur cet espace en tentant de casser le moins de liens possibles — mais aujourd’hui la situation m’est devenue problématique. Je ne souhaite pas que mes partages, mes émotions, mes apprentissages viennent servir les intérêts d’une oligarchie aux idées nauséabondes (GAFAM, IA, etc). C’est la raison pour laquelle cette page agrégera dorénavant les dernières publications seulement, sans archives.

Vous pouvez partager une section particulière en utilisant les liens des ancres des titres mais ce sera assurément de l’éphémère, par exemple pour votre réseau social préféré. Pour une citation plus pérenne, par exemple sur un blog, vous pouvez citer quelques phrases pour que le contexte soit conservé à minima mais pas la totalité d’une publication.

## [Journalien](https://larlet.fr/#journalien) 2026-12-12

_J’avais commencé dans mon [calendrier de l’IAvent](https://larlet.fr/#iavent) (qui continue son bonhomme de chemin) mais finalement j’ai trop de choses à dire._

Si la mise en production d’une première version n’est pas inconfortable c’est qu’on a trop attendu. Voici donc [Journalien](https://journalien.larlet.fr/) qui est ma première expérience publique de produit développé en m’assistant de LLMs locaux.

J’ai essayé d’y apporter du soin et de sortir de l’esthétique IA. C’est un produit sur lequel j’ai beaucoup itéré au cours des années donc je savais plus ou moins où j’allais pour ce nouveau jet. Cela ne m’a pas empêché d’être frustré par la rapidité d’exécution qui laisse moins de temps à la réflexion. Je me suis rapidement laissé embarquer dans un rythme qui ne permettrait pas de faire un bon produit sans avoir autant d’expérience sur le sujet.

Je voulais tester plusieurs choses au cours de cette expérience et notamment :

**Est-ce qu’il est possible aujourd’hui de faire une application en 3 (bons) prompts ?** La réponse est clairement non, ça prend toujours du temps et de l’attention. Il y a des moments compressibles comme la génération du code mais il y a toute la réflexion, l’usage, le questionnement du besoin qui nécessitent de laisser maturer le produit. En parallèle, il y a plein d’ajustements techniques (performances, sécurité, accessibilité, etc) que j’ai demandé à la main. C’est probablement automatisable mais pour une première expérience je voulais m’assurer de ce qu’il se passait.

Anecdote emblématique : un LLM m’a trouvé une faille dans la lib `markdown-it`. Après double vérification, il ne l’avait pas utilisé de manière conforme initialement, la documentation disait explicitement de surcharger l’instance (plutôt que de passer une option).

**Est-ce que ça m’a libéré du temps ?** La réponse est très mitigée à ce sujet. Travailler avec un LLM est un processus très haché qui rend encore plus floue la frontière avec le travail. On se retrouve rapidement pris dans une autre forme de flow qui demande probablement un temps d’adaptation mais qui est épuisante au début.

Je voulais aussi essayer de décompter le temps passé par la machine en comparaison au mien. J’arrive à des totaux assez proches ce qui reflète assez bien le travail en pAIr.

**Est-ce que j’ai appris des choses ?** Il faut distinguer ce que j’ai appris de la technologie employée elle-même de ce que j’ai appris dans ma conception technique d’un produit.

Côté LLM et son propre outillage, c’est sûr que j’ai appris des tonnes de choses mais bon les outils qui créent leur propre jargon et qui demandent des heures de paramétrage adéquat sont généralement ce que j’essaye d’éviter. J’ai bien aimé explorer les concepts par contre et ça m’a permis d’étendre l’arbre de mes pensées à ce sujet (cf. calendrier en cours encore une fois).

Côté produit ça demande une très grande rigueur lorsque l’exécution est beaucoup moins couteuse. C’est mon principal apprentissage : ce n’est pas parce qu’on peut tout faire et qu’on est incité par le LLM à le faire qu’il faut dire oui à tout ! J’apprécie les produits qui sont le résultats de choix conscients et je crois être arrivé à quelque chose dans le style.

Côté technique enfin, il y a la frustration de m’être imposé le proxy du LLM jusqu’à un certain point. Le résultat est assez propre et j’ai fait très peu de retouches manuelles. L’avantage de le lancer en local c’est que j’ai le temps de voir ce qui est essayé, d’apprendre des branches élaguées, d’imaginer là où va aller le LLM par anticipation. Je joue avec la machine, je contrains le LLM a être un outil d’apprentissage plus qu’un exécutant.

**Est-ce que ça m’a fait aller plus vite ?** Le gain en productivité _ressentie_ est assez élevé. Maintenant lorsque je me fie au réel et au [décompte des crédits](https://journalien.larlet.fr/?demo) ça représente tout de même pas mal d’heures… de l’ordre d’une semaine de travail (si on ne compte que le mien). J’aurais certainement pu produire le même outil en une semaine sans LLM. Mais…

Plus que l’interface, ce qui m’intéressait était tout ce qu’il y a autour : les tests et les [spécifications](https://journalien.larlet.fr/specs/) à jour, la cohérence de l’ensemble, la conf de build/lint/etc. Et là pour tout garder synchronisé au fil du temps les LLM sont très puissants, il s’agit de leur principal intérêt pour mon usage. Avoir un contexte synchronisé aussi large (et encore je suis contraint de m’en tenir à une centaine de milliers de tokens en local !) permet de réassigner mes propres tokens neuronaux.

**Est-ce que je suis content du résultat ?** Oui si je considère que c’est une base stable pour la suite. Je me suis limité à générer des liens avec les données encodées pour partager des entrées unitaires mais un journal d’équipe nécessite plus que ça ! Je me demande ce que ça pourrait donner avec une intégration dans ActivityPub par exemple, ou ATproto [maintenant que ça n’est plus openbar](https://atproto.com/guides/spaces) sur les données. Est-ce que ça pourrait être envisagé sur d’autres protocoles comme des boites IMAP ? De quel taille pourrait être ce réseau de journaux entrecroisés ? Etc.

C’est là où je veux vérifier si la puissance apparente des LLM me permet d’aborder ces gros sujets avec confiance alors que je n’arrive pas à trouver l’énergie nécessaire pour me plonger dedans ces dernières années.

**Est-ce que c’est encore un pet project de TechBro qui ne prouve rien et qui ne va servir à personne ?** Presque.

Si ces réflexions vous font cogiter et que cela vous donne l’envie que l’on fasse un bout de chemin ensemble, vous pouvez suivre [mon travail du moment](https://larlet.com/) sur la page dédiée. N’hésitez pas à initier une rencontre 🤗.

## [IAvent](https://larlet.fr/#iavent) 2026-12-01

En préambule, ce que j’avais écrit en amont d’une session de groupe de parole autour de l’IA fin novembre :

> Je me sens… démuni face au cataclysme.  
> Je suis en colère… que les inégalités se creusent.  
> Je suis surpris… que ça fonctionne aussi bien.  
> Je suis déçu… du peu de recul de la profession.  
> J’ai l’espoir que… chacun·e réussisse à trouver sa place.

_Je vais ajouter une entrée par jour dans ce même article pour éviter de flooder votre aggrégateur._

### 01 - Skills

Les _skills_ sont des fichiers _markdown_ qui sont sensés donner un contexte global d’exécution des prompts. Il faut un peu y croire et le mien ressemble à ça :

> - I am a senior web developer
> - Use clean and minimalist coding style, do not overthink except when a plan is asked
> - Use readable variables, no magic numbers
> - Do not overcomment but update main documentation
> - Care about accessibility, always, ask in doubt
> - Document the repository in an `ARCHITECTURE.md` file
> - Document what you are doing in a `JOURNAL.md` file regularly while processing the prompt (useful if you crash in the middle)
> - Read `ARCHITECTURE.md` and `JOURNAL.md` once per session, not before every edit
> - Use just, uv, ruff, ty, pytest and biome for tooling
> - Most of the time `public/` is a build artifact (gitignored): never hand-edit or commit files there
> - Use firefox if you need to test with playwright
> - For HTML, CSS or JS non-trivial edits, use the `modern-web-guidance` global skill, tell me if you deviate from it
> - Avoid react and tailwindcss but reuse external libs if pertinent
> - Run `just test` and `just lint` to check your changes
> - Let me know if there is any telemetry associated with tooling and deactivate it by default
> - Learn me something technical about the iteration at the end
> - If something is surprising about the data, tell me about it before proceeding
> - Do not commit anything (except asked explicitly)

C’est un document qui évolue au cours du temps, c’est sa version arrêtée aujourd’hui.

Selon votre outil, il est possible d’ajouter des _skills_ généraux directement depuis le prompt, par exemple si vous voulez combiner IA × GAFAM :

> Install the skill from https://github.com/GoogleChrome/modern-web-guidance as a global skill. It's the Chrome/Edge/Firefox/MDN "Modern Web Guidance" Agent Skills package — install the modern-web-guidance skill pack (and chrome-extensions if it's a Chrome extension project). Disable all telemetry for that package.

Au passage, ajoutez `export DISABLE_TELEMETRY=1` à votre `.zshrc` ça ne fait pas de mal.

### 02 - Lock-in

J’utilise Qwen3.8 27B en local avec Bionic (de LM Studio) que j’ai pris le temps de configurer pour mon usage et j’ai des résultats très pertinents avec. Cela me dérange pour plusieurs raisons mais notamment car il s’agit d’un produit propriétaire. Ne pas vouloir d’Anthropic ou OpenAI mais être dépendant d’un autre intermédiaire ce n’est que déplacer le problème — que je déplace déjà pas mal dans tous les sens par ailleurs, je sais…

Je passe la journée à essayer de servir le même modèle avec MLX-Serve et Qwen Code Desktop en harnais (qui sont tous les deux open-source). Je n’arrive pas à retrouver une configuration qui me permette de retrouver mes petits, il y a trop d’options que je ne comprends pas encore et pourtant je pensais avoir exploré pas mal sur le sujet ces dernières semaines…

Il y aurait peut-être un tutoriel à faire à ce sujet mais il serait invalide quelques jours plus tard tellement ça évolue vite. Peut-être que ce calendrier va finir par ressembler à cela ? Est-ce que l’on peut s’en tenir à de grands concepts ?

### 03 - Rythme

Plus j’en discute avec des interlocuteur·ices, plus je réalise à quel point les LLM introduisent une asymétrie de rythme. Lorsque le code n’est plus le goulot d’étranglement, sur qui/quoi repose la charge de freiner l’évolution — ou la création — du produit ? Si l’on arrive à déployer plus rapidement que ce que les utilisateur·ices peuvent essayer, comment temporiser ? Comment accompagner dans l’exploration des nouvelles fonctionnalités ? Comment faire évoluer une équipe complète lors de ces changements de paradigmes ?

Je me demande quel pourrait être mon rôle dans ces évolutions. Ce n’est pas tant de _savoir prompter_ que de pratiquer les concepts autour des produits, de comprendre le métier et les besoins utilisateur·ices, d’avoir l’expérience technique pour arbitrer certaines décisions.

Et puis il y a les différences de rythme dans les équipes hybrides avec des personnes faisant usage des LLM et celles refusant cela. Comment prendre soin des deux parties ?

### 04 - Température

La température, c’est ce qui va vous faire quitter les maximums locaux pour aller explorer d’autres vallées. Bon mathématiquement, c’est la taille de la table de ping-pong au sommet de la courbe de Gauss. Proche de 0 et vous aurez la réponse sans surprise la plus moyenne possible, le tour du jardin, en s’approchant de 1 vous allez potentiellement faire un tour du mont-blanc. Cela dépend de la « créativité » de la tâche, gros guillemets ici bien entendu.

Pour du code, j’aime bien m’en tenir un peu en-dessous de 1 — certain·es préconisent jusqu’à 0.7 mais je préfère plus élevé car je sais repérer lorsque ça dérape et ça m’intéresse d’explorer plus large.

Pour de la planification, on peut soit monter cette valeur, soit monter le niveau de raisonnement. Soit les deux mais ça commence à être long avec ma configuration et l’exploration de vallées trop éloignées peu mener à des choses pas pertinentes du tout, voire erronées.

### 05 - Modèles

Le choix du modèle fait une grosse différence, logiquement. Avec 48Gb de ram, je ne peux pas me permettre plus qu’un modèle autour des 30 milliards de paramètres. Ça semble être suffisant pour mon usage qui est souvent sur de petits projets qui nécessitent un contexte que j’essaye de restreindre au maximum. J’ai besoin de ces contraintes pour apprendre à utiliser de telles technologies. Choisir entre 3 nuances de Claudes doit être tellement limitant d’un point de vue intellectuel.

Il y a de nombreuses différences à considérer : est-ce qu’on veut pouvoir traiter un rendu visuel ? (Oui je parle de toi, bug CSS) Est-ce que l’on veut privilégier l’usage de la RAM, du GPU, du CPU, d’un cache disque ? Est-ce que nos sous-tâches peuvent être réparties sur des agents moins gourmands ? Etc.

Sans oublier la question des biais bien entendu mais cela fera l’objet d’une future entrée dédiée.

### 06 - Journal

La première chose que j’ai demandé à un LLM d’automatiser dans un SKILL (voir plus haut) était d’écrire un journal. [Pas si étonnant](https://www.24joursdeweb.fr/2022/traces-de-developpements/) vous me direz. J’ai toujours ce besoin d’accorder de l’importance au chemin autant qu’au résultat et les LLM sont surtout des générateurs de résultats _par défaut_. Ce qui est probablement révélateur de notre époque mais c’est un autre débat…

C’est un fichier que je viens souvent enrichir de ma propre prose/expérience. Plus qu’un `git log` qui explique le _pourquoi_ d’une façon relativement technique, j’y consigne aussi le _pourquoi_ mais d’un point de vue humain. Comment est-ce que je me sens vis-à-vis de cette itération ? Quelle énergie est-ce que cela m’a pris ? Quelle a été la motivation profonde d’un tel changement ? Il y a des choses qui ne peuvent pas être générées.

Si je dois utiliser les LLM, autant que ce soit à ma sauce. Karl parle de [backcountry coding](https://www.la-grange.net/2026/10/22/manifs) et j’aime bien la métaphore vu ma pratique avec des skis aux pieds.

🧑‍🔬 Aujourd’hui, j’ai combiné mes journaux personnels et des dépôts git pour faire de l’archéologie technologique et tenter de raconter l’histoire d’un logiciel avec l’aide de Qwen 4 35B. Le croisement de ces sources a généré quelque chose de trop pertinent, mes sentiments sont très tiraillés par l’expérience. Encore une histoire de [Centaure vs. Minotaure](https://larlet.fr/#mythologia).

### 07 - Facturation

J’avais l’habitude de dire que je sortais courir pour corriger des _bugs_ ce qui n’était pas tout à fait faux en soi — c’était même un _running gag_ 🙃. Cela m’interrogeait déjà sur le temps facturé vu que j’ai choisi d’être rémunéré au temps passé sur un produit mais j’arrivais à m’en accommoder.

Aujourd’hui, lorsque je planifie une heure le soir et que ça travaille 6h pendant la nuit le rapport n’est plus du tout le même et je suis bien embêté. Est-ce qu’il faut repartir sur une rémunération à la tâche ? Est-ce qu’il faut trouver une tarification hybride ? Est-ce que je rends explicite une taxe carbone dédiée à l’IA ?!

Un autre aspect qui me titille c’est qu’en étant payé à l’heure, est-ce que je ne suis pas en faute professionnelle lorsque je choisis sciemment de ne pas utiliser les outils les plus rapides ? En refusant d’utiliser les modèles distants à la frontière ? Est-ce qu’il faut que j’expose explicitement ce choix au client ? Tout un argumentaire doit être réinventé à ce sujet avec probablement une pincée de littératie comme toujours.

Je suis intéressé par vos propres choix à ce sujet si vous voulez m’envoyer un petit courriel 💌.

### 08 - Triangle

Je suis encore en phase d’exploration à ce sujet mais j’ai l’impression d’avoir de meilleurs résultats en utilisant le triangle spécifications-tests-code tel que [décrit par Drew Breunig](https://www.dbreunig.com/2026/03/04/the-spec-driven-development-triangle.html). Le bon côté c’est que je n’ai qu’à pointer l’agent vers cette URL pour qu’il applique la méthode au projet. Et lors des itérations, souvent celui-ci me raconte qu’il a réussi à rattraper des choses grâce au triangle.

La difficulté avec ce type de méthode a toujours été la synchronisation entre les 3 sommets du triangle et les robots sont assez rigoureux à ce sujet. Le bonus étant que l’implémentation peut plus facilement être remplacée ou forkée sans pour autant se retirer d’une partie du commun. La valeur est dans le triangle mais le sommet _code_ peut ne pas être le même, il y a tout un cercle à explorer à partir du segment initial (qui lui aussi peut être variable, oui ça demande de visualiser tout ça un peu dans l’espace ✨).

Lorsque je pense la mise en commun d’un outil technologique aujourd’hui, je pense de plus en plus qu’elle se situe à une échelle supérieure à celle du code. Ce que l’on partage c’est la finalité et la vérification que le chemin a été emprunté mais pas forcément le chemin en lui-même.

Gaspillage, émancipation, a-gouvernance, neo-tech, à vous de juger. Est-ce que ton outil est _open-triangle_ ?

### 09 - Forge

Si on va plus loin, les outils actuels autour de la revue de code sont probablement obsolètes et nécessitent de nouvelles façons de penser le logiciel. Par exemple ne pas _forker_ du code mais ses spécifications et ses tests si on considère la version triangle ci-dessus, mais il pourrait y avoir pas mal d’autres approches. La forge elle-même pourrait être une spécification commune plus qu’un outil centralisé 🙃.

Que devient une revue de code dans ce contexte ? Quelle est la place de l’humain dans des échanges de code ? Est-ce qu’une interface visible est encore pertinente après tout ? Que serait une revue de spécifications ? D’interopérabilité ? De cohérence ? D’impact ?

J’ai bien conscience de _speedrun_ le game de l’IA depuis que j’ai en partie accepté son usage en serrant les fesses (ou desserrant, c’est selon) mais j’ai tout de même l’impression qu’il y a encore pas mal d’impensés à ces sujets. La forge est le lieu où l’on travaille la matière et on est en train de passer du métal à l’électronique. Le marteau et l’enclume sont probablement à mettre de coté…

### 10 - Bac à sable

Depuis quelques jours, je me concentre sur un vrai produit : quelque chose que je veux égoïstement utiliser mais qui pourrait être utile à d’autres.

Cela me fait réaliser à quel point un produit demande de l’attention. La génération de code n’est vraiment qu’une infime fraction de la conception et il y a des moments où aller trop vite à ce niveau est contre-productif.

Je ressens aussi la frustration d’être parti dans l’idée de ne pas du tout toucher au (vibe-)code. Après quelques jours, j’ai fini par craquer. Ce sont des ajustements que j’aurais pu demander à mon GPU mais honnêtement ça allait plus vite à la main. J’apprends à reconnaître les tâches automatisées qui sont plus utiles que d’autres dans ce nouveau contexte.

L’avantage de cet outil, c’est que je l’ai codé tellement de fois que je ne me sens pas trop dépaysé. Non, ce n’est pas un moteur de blog 😛.

### 11 - Inconfort

Si la mise en production d’une première version n’est pas inconfortable c’est qu’on a trop attendu. Voici donc [Journalien](https://journalien.larlet.fr/) qui est ma première expérience publique de produit développé en m’assistant de LLMs locaux.

J’ai essayé d’y apporter du soin et de sortir de l’esthétique IA. C’est un produit sur lequel j’ai beaucoup itéré au cours des années donc je savais plus ou moins où j’allais pour ce nouveau jet. Cela ne m’a pas empêché d’être frustré par la rapidité d’exécution qui laisse moins de temps à la réflexion. Je me suis rapidement laissé embarquer dans un rythme qui ne permettrait pas de faire un bon produit sans avoir autant d’expérience sur le sujet.

[Version longue.](https://larlet.fr/#journalien)

### 12 - Quitter

Chaque semaine, une personne suffisamment connue dans ma bulle pour que je m’en rende compte quitte la profession. Dernier en date [Francesco Schwarz](https://isellsoap.net/articles/ai-made-me-quit-my-developer-career/) et je le comprends. Je me pose moi-même pas mal de questions à ce sujet.

Quel intérêt de passer de _full-stack_ à _full-SIck_ lorsqu’on porte de l’intérêt au _comment_ ? Lorsqu’on aime transmettre cette partie du chemin ? Lorsqu’on aime travailler avec ses pairs plutôt qu’un terminal — aussi intelligent soit-il ?

[Chris Coyer](https://ai.chriscoyier.net/notes/2026-12-09-ai-made-me-quit/) pense que les personnes restantes vont devoir se concentrer sur ce qu’on fait et qui aide les utilisateur·ices. Je crois surtout qu’elles vont devoir se concentrer sur ce qui aide les personnes riches à devenir encore plus riches.

### 13 - Faute

Je me demande si ne pas tester son produit avec un LLM pour s’assurer d’un niveau de sécurité adéquat pourrait devenir une faute professionnelle. Et du nombre de rapports à générer pour pouvoir se couvrir en cas d’incident. Où l’on devient dépendant des LLM à cause des LLM.

Et le corollaire bien sûr : est-ce une faute professionnelle que de rendre un produit complètement dépendant des LLM ? Au sens de ne pas pouvoir le maintenir sans.

J’ai pas mal de questionnements comme ça en ce moment, sur ce qui nous force la main. Sur la création de son propre temps de travail. Sur mes responsabilités.

### 14 - Vitesse

Pour rebondir sur la case précédente et après quelques échanges sur masto, il y a une question de réactivité dans tout ça. Est-ce que je me sens pris en défaut si je n’utilise pas l’outil le plus rapide mis à disposition dans une configuration où il est important d’aller vite (typiquement une faille de sécurité) ? Et en amont, la question se pose aussi si je n’ai pas utilisé l’outil le plus puissant à ma disposition pour évaluer les risques d’intrusion.

Et là on parle de sécurité où tout le monde s’accorde à peu près à penser que la célérité est importante. Mais _quid_ de la rapidité à arriver sur un marché ? De corriger un bug pour un gros client ou investisseur ? D’une date butoir annoncée ? Où poser la limite ?

On en revient aussi à la case numéro 07 relative à la facturation. Quelle est ma valeur (pécuniaire) dans tout ça lorsque des robots répondent finalement à d’autres robots ?!

### 15 - Parole(s)

Nouveau groupe de parole ce midi autour de l’IA. Je crois que j’ai besoin d’en parler, et j’ai l’impression de ne pas être le seul. Ces technologies nous isolent à dessein, tout lien humain créé ou préservé devient un acte de résistance.

Pas contre les machines mais contre d’autres humains qui développent sciemment les outils affaiblissant nos relations.

Ce n’est pas tant l’outil qui m’inquiète mais tout ce que ça entraîne en terme d’évolution de la société :

- ne jamais s’entendre dire non
- avoir des réponses instantanées
- ne pas ressentir de jugement (⚠️ à double tranchant, je détaillerai plus tard)
- ne plus avoir besoin de l’autre
- moins questionner le savoir, la source
- être tributaire du renforcement de certains biais
- etc etc paroles paroles

## [Treize](https://larlet.fr/#treize) 2026-11-27

Une autre page s’écrit. Treize années de bonheurs et d’apprentissages.

![Une machine à écrire sur une table vue de dessus avec des mains d'enfant qui tapent sur les touches.](https://larlet.fr/static/2026/treize.jpeg)

## [AIvolution](https://larlet.fr/#aivolution) 2026-11-24

En réaction à [Contributing to Muru](https://github.com/muruhq/muru/blob/develop/CONTRIBUTING.md#how-contributions-work) par Graham Dumpleton

> Muru takes contributions as requirements, not as code. Pull requests are limited to collaborators. Everyone else contributes by describing what they need […]
> 
> Muru is developed with extensive use of AI coding agents, directed and reviewed by its creator. See the About page in the documentation for the full statement.

On discutait de ce qui pourrait émerger de ces nouvelles approches du développement avec [Yohan](https://yohanboniface.me/) ce matin. En prenant un exemple appliqué comme [uMap](https://umap-project.org/), que signifie un produit numérique si le code n’est plus important. Est-ce qu’il s’agit de mettre en commun des spécifications (+ tests ?) dans lesquelles faire picorer son LLM ? Elles-mêmes plus ou moins générées par des LLM ? Est-ce qu’il y a encore un quelconque intérêt à mettre en commun tout court ?

Est-ce qu’il pourrait y avoir des distributions uMap au même titre que les distributions Linux avec des orientations claires en terme d’interfaces et de fonctionnalités par défaut ? Est-ce qu’il resterait même un cœur au projet autre que les liens de sa communauté ?

Aujourd’hui, n’importe quel LLM saurait générer une page web comportant une carte affichant des données, l’enjeu d’un outil comme uMap n’est plus la publication mais le partage et l’exploration. Peut-être que cette évolution va davantage vers des protocoles et formats ouverts pour rendre ces outils décentralisés interopérables. Est-ce qu’il ne faudrait pas davantage miser sur une intégration d’ActivityPub ou d’ATproto pour s’échanger des cartes indépendamment de l’outil de production ?

---

Comment se passe l’apprentissage et la progression dans ces circonstances ? Auparavant, une revue de code était l’occasion de transmettre des choses, si des robots répondent aux robots on perd ce contact là. Est-ce qu’il s’agit dorénavant de transmettre des _skills_ et autre instructions au _agents_ comme on a commencé à [le faire sur uMap](https://github.com/umap-project/umap/blob/master/AGENTS.md) justement ?

À quel moment est-ce que l’on apprend à faire des choses entre humain·es ? Où est la matière que l’on pétrit ensemble pour alimenter notre relation ?

---

> co/core is a place where people share the compute they already own to run AI for each other, instead of renting from a handful of giant providers. It's an experiment in inference we build, share, and own together — and your existing code works as-is, because we speak the same standard API everything else does. The models are open ones that run on the hardware people already have. — [An AI cooperative.](https://cocore.dev/)

Et si certaines personnes contribuent avec des spécifications, d’autres pourraient contribuer avec leurs GPU. Est-ce que l’on résoudrait une forme de _tragédie de la maintenance_ ainsi ? Notamment pour les petits groupes où une personne se prend la charge technique du fait de ses compétences. Quelle est l’énergie que l’on veut mettre dans un projet… prendrait un sens tout à fait littéral.

Quelles (inter-)dépendances est-on prêt·es à accepter en commun ? Comment rendre ces échanges d’énergie équitables pour les différentes personnes membres du réseau ? Quelle stratégie de gouvernance qui ne repose pas sur le capital en GPU ? Quelle valeur pour le travail humain restant ? Comment ne pas tomber dans une spécocratie ?

---

Je n’arrive pas encore à cerner la granularité adéquate pour éviter la réécriture complète de la part des LLM. Le fait d’expérimenter localement me donne par contre un ordre de grandeur de la durée nécessaire en fonction de la tâche. Comment réussir à avoir une réutilisation / compaction de tokens entre machines distantes ? De manière décentralisée aussi, sinon on retombe dans les travers des oligarques. Ce niveau de granularité est important pour estimer la taille des spécifications adéquate en amont.

Quel est le niveau de confiance que je peux accorder à mon réseau lorsque je fais tourner mes opérations dessus ? Comment m’assurer que les modèles proposés — ou leurs réponses ! — n’ont pas été altérés ? Faut-il des tiers de confiance entre les nœuds ? De nouveaux protocoles d’échanges de tokens / données sécurisés ?

---

Que signifie faire équipe lorsqu’on est accompagné par ces technologies qui ne sont pas faites pour être utilisées en groupe ? Chacun·e y va de son petit coup de pinceau mais ça ne fait pas œuvre pour autant, comment maintenir le lien nécessaire entre les personnes pour ressentir quelque chose qui dépasse la somme des contributions individuelles ?

Comment passe-t-on du _je m’amplifie_ au _nous performons_ (au sens musical du terme) ?

---

Que faut-il accepter pour acquis dans le contexte actuel ? S’autoriser à penser de telles évolutions encourage les usages, le fait même de les écrire ici ouvre potentiellement des pistes qui font la promotion des LLM. Quelle est ma part de responsabilité dans ce processus ? Quelles alternatives ?

Si les pratiques / standards autour des outils numériques évoluent, comment éviter la scission entre deux façons d’imaginer un futur qui pourraient utiliser les mêmes briques logicielles ? Est-ce même souhaitable ?

---

_Est-ce que Qwen me laisse un peu trop de temps pour penser, et donc écrire ? (Oui.)⁣_

## [Rémunération](https://larlet.fr/#remuneration) 2026-11-23

En réaction à [pourquoi j'écris cela](https://www.la-grange.net/2026/10/02/ecrire) par Karl Dubost

> Je comprends tout à fait les ingénieurs en informatique qui sentent le sol se dérober sous leurs pieds. Mais c'est vite oublier que le monde peut encore être enlumineur, menuisier, imprimeur, peintre, poète, artisan fabricant de parchemins, réaliser des bougies en cire naturelle, créer un jardin, traduire un texte soi-même, rien ne l'empêche. Ce qui fait peur à toutes ces personnes n'est pas la technologie, ils utilisent déjà une technologie, l'écriture, qui a transformé de nombreuses professions auparavant ; ce qui fait peur à toutes ces personnes, c'est la perte de la rémunération qui accompagne la massification de la technologie là où ils étaient les uniques porteurs de la compétence. Ce vertige-là est difficile. Ce vertige-là est terrible.
> 
> PS : Note pour soi-même. Je sais d'ores et déjà que ce billet va me poser des problèmes. Qu'il sera déformé, utilisé pour ou contre quelque chose. L'écriture sert à cela aussi. Pour l'instant, c'est là un instant de mes réflexions.

_PreScriptum : pour faire écho au PS de Karl, je me demande parfois si le fait d’avoir retiré mes archives n’est pas un aveu d’incohérence vis-à-vis de mon évolution forcée et anticipée trop difficile à supporter…_

La rémunération est un enjeu important dans cette évolution et je ne crois pas qu’il faille le négliger, loin de là. Il s’agit d’une profession qui a toujours été relativement bien payée en regard de sa pénibilité. Beaucoup de personnes ont bénéficié de ce statut pour devenir des _transfuges de classe_, moi le premier.

Cependant, j’ai le sentiment qu’il s’agit d’un malaise plus profond qu’une simple question d’argent.

Il y a le goût de la recherche, de la découverte, de l’apprentissage qui est vraiment transformé avec les LLM. Il n’est pas inexistant car il peut être déporté vers ces nouveaux outils mais ce n’est plus la même saveur, assurément. Cela remet en question l’intérêt du métier lui-même. Et ce n’est pas rien lorsqu’on a passé une grande partie de sa vie devant un clavier.

Il y a la reconnaissance sociale qui vient changer la façon dont le monde nous regarde et nous apprécie. Bien sûr qu’il faudrait savoir le dépasser, et bien sûr qu’il est néanmoins important car on n’y arrive pas. On touche ici à l’identité et à une forme d’utilité sociétale qui s’est construite pendant des années et qui s’écroule brutalement.

Il y a la dépréciation de sa propre personne, de réaliser que la machine — avec beaucoup d’énergie — arrive à faire plus vite et souvent mieux (soyons honnêtes). Le capital technique acquis durant toute une carrière s’évapore et sa propre utilité avec. Le sens que l’on a pu trouver dans ce métier n’est plus.

Il y a les échanges avec les pairs qui permettaient de faire communauté, de bâtir des communs ensemble. C’est un peu enjolivé mais il y a tout de même quelque chose que je ressens comme une perte à ce niveau. La double peine étant que ces précédents partages soient à l’origine des LLM.

Il y a la réalisation que l’on peut difficilement aller à contre-courant lorsqu’on est face à de telles forces à l’œuvre. Un peu d’humilité ne fait jamais de mal mais là il s’agit davantage d’impuissance généralisée. Mon agentivité même est remise en question, ainsi que celle de ma communauté.

Il y a le choix de ses interactions sociales qui pour certain·es est un confort et pour d’autres s’approche davantage d’une nécessité. C’est mon cas et je sais qu’une nouvelle évolution de mon métier va venir bousculer mes routines sociales, ce que je vis avec une certaine appréhension.

Il y a la tristesse d’avoir vu des proches se ruer dans cette ouverture sans aucun recul ni aucune remise en question. L’appât du gain égoïste prenant le dessus sur toute autre considération que je qualifierais d’humaniste. Il va me falloir des années pour accepter cela.

Ces aspects sont plus vertigineux que mon compte en banque.

## [Maintenir](https://larlet.fr/#maintenir) 2026-11-22

Quelques notes sur la _Formation de premier soins pour les adeptes du ski nordique_ à laquelle j’ai assisté mercredi dernier pendant 8h. Il y avait pas mal de pratique et ce sont vraiment des notes de mémoire. L’écrire me permettra peut-être d’en retenir une plus grande partie car la journée était dense.

On parle de _maintenir la vie_ et non de _sauver des vies_, nous ne sommes pas du personnel soignants et nous sommes dans un environnement exigeant. On parle de conditions isolées lorsqu’on est à plus de 30 minutes d’une route carrossable (en étant valide !). Les ambulancier·es ne sont normalement pas assuré·es pour pénétrer dans le bois et s’arrêteront là où arrive à se rendre leur ambulance.

Au Québec, il est obligatoire de prêter assistance à une personne en danger tout en respectant son non-consentement (si possible écrit 😬). Cela vient avec une forme de corollaire important :

> Qu’elles exercent leur activité dans le cadre d’une pratique libre, autonome ou d’un groupe encadré, les personnes qui viennent en aide à quelqu’un dans le besoin sont protégées par ce qui est connu comme le moyen d’exonération du « bon samaritain ». Ce principe est prévu à l’article 1 471 du Code civil du Québec. Cet article permet d’exonérer une personne qui porte secours à autrui et qui, par la même occasion, cause un préjudice à la personne secourue. — [Le cas particulier de la personne qui porte secours (« bon samaritain »)](https://reseaupleinair.quebec/site/assets/files/2261/gpes_randonnee-nordique_2025.pdf#page=89)

---

La [pyramide importante](https://manuel.siriusmedx.com/fr-ca/Content/Resources/Images/e-l-evaluation-de-la-victime/SEP_pyramide_06_FR.JPG) à garder en tête.

Toujours aborder une personne allongée par l’avant pour ne pas qu’elle soit tentée de tourner la tête, surtout lorsqu’on suspecte une blessure à la colonne. La première évaluation se fait de la tête aux pieds, elle consiste à vérifier les saignements extrêmes.

---

L’application d’un garrot fait très mal, il s’agit de fermer le robinet. Être explicite sur ce que l’on va faire avant l’opération mais ensuite être directif pour aller au terme de la pose (plus aucun écoulement) sinon ça ne sert à rien. Toujours indiquer l’heure de pose.

Si on sait que les secours ne vont pas arriver avant 6h, on peut tenter une réouverture dans les 2 premières heures mais si ça continue à pisser le sang il faut refermer définitivement et le membre sera très probablement perdu. On met la vie au-dessus des pertes éventuelles d’intégrité.

---

Les pupilles sont une fenêtre vers le cerveau, s’il y a un problème à ce niveau là il sera visible en analysant les yeux.

Sous le choc de l’accident une personne peut ne pas sentir certaines de ses blessures (aussi masquées par d’autres douleurs).

Faire attention aux articulations lors des manipulations, d’autant plus lorsque la personne est inconsciente et/ou en hypothermie. Vérifier le bassin et les clavicules par compression du corps.

---

Il y a plusieurs niveaux de gelures. Au premier niveau il est possible de réchauffer avec un peau à peau mais sans frotter !

Lorsque ça devient cireux, la façon de réchauffer les tissus devient critique (eau chaude à la bonne température, membre entièrement submergé, etc). Et surtout ceux-ci ne doivent surtout pas regeler ou alors c’est amputation inévitable. S’arrêter en refuge pour traiter des doigts peut s’avérer problématique si on n’a pas de quoi être certain d’être en capacité de garder ces extrémités au chaud lors du retour.

Le dégel est extrêmement douloureux, au point de faire un malaise vagal s’il n’y a pas d’anti-douleurs administrés en parallèle.

S’il y a des gelures, il y a très certainement une hypothermie en cours qu’il faut traiter en priorité.

---

L’hypothermie devient critique lorsque la personne s’arrête de grelotter. Il faut essayer de l’alimenter et de l’hydrater en premier lieu, puis faire de l’exercice si en état mais attention à l’afflux brutal de sang froid des extrémités vers le cœur, y aller progressivement (effet « After drop »).

Pour éviter l’hypothermie en cas d’accident et après avoir géré la blessure, il y a la technique du _burrito_ mais cela demande du matériel :

- un matelas de sol pour isoler de la neige
- une couverture de survie pour maintenir la chaleur du corps, même mouillé (dans l’idéal il faut changer la personne…)
- une couche chaude (duvet, couverture, etc)
- une bâche pour emballer le tout

Pour le transport il y a du matériel dédié comme le [nanotraino](https://nanotraino.com/) fait au Québec mais il faut de toute façon être à plusieurs.

Il est difficile de faire un feu par -20°C, ça demande de l’entraînement — tell me about that…

Le [tableau récapitulatif](https://manuel.siriusmedx.com/fr-ca/Content/Resources/Images/i-les-blessures-et-les-urgences/Fig%20441%20Hypo_FR.png).

---

En cas de corps pénétrant / transperçant, il faut laisser la branche ou le bâton de ski en place et se débrouiller pour faire un bandage autour (à part si ça affecte les voies respiratoires). Il est recommandé d’avoir une petite scie sur soi à cet effet…

Une attelle peut se faire avec des branches mais celles en aluminium ne pèsent que 130g et sont beaucoup plus rapides à mouler/fixer. Dans un contexte hivernal le temps de pose a son importance, notamment pour la personne qui manipule les bandages à mains nues.

Le tape à hockey fonctionne mieux que le ducktape lorsqu’il fait froid. #WeTheNorth

---

La fonction SOS d’un téléphone envoi un signal avec la position à un tiers qui va ensuite contacter les institutions locales pour déployer les secours (911 généralement). Les secours vont vouloir maintenir la discussion, ce n’est pas forcément la priorité considérant qu’ils ne vont pas arriver dans les 15 minutes. En région isolée, on privilégie le long terme car les interventions sont longues.

> Le système RECCO intégré aux vêtements c’est pour chercher des cadavres. (Ouch.)

Les balises de type SPOT à abonnements permettent d’échanger avec les secours comparé à des balises d’urgence qui émettent juste un point d’incident. Cela peut avoir une influence psychologique importante dans ces situations (sans compter la qualité des informations additionnelles transmises).

---

En cas de chute dans un lac gelé (par « chance » un des participants avait expérimenté cette situation), il y a la règle du 1-10-1 :

- 1 minute pour ne pas paniquer suite au choc, sinon on se noie direct ;
- 10 minutes pour essayer de ressortir de l’eau (au moins le tronc, ne pas oublier qu’on a sac à dos et skis) en revenant de là où on vient car c’est a priori une épaisseur de glace suffisante pour son poids ;
- 1 heure avant de mourir d’hypothermie, ça laisse le temps d’avoir une potentielle aide extérieure ou trouver un moyen de se réchauffer tout seul.

Sans assistance c’est vraiment compliqué de s’en sortir. La personne était sur une piste de ski de fond et a réussi à sortir avec ses skis avant d’aller le plus vite possible — pour se réchauffer — au chalet d’accueil du parc.

---

Dans certaines situations, il va falloir se mettre soi-même en sécurité au détriment de celle de la personne blessée. Je ne vous souhaite pas d’avoir à faire ces choix.

L’histoire de Daniel Lefebvre circule beaucoup dans la région (je me suis occupé pour la corvée annuelle de la piste de ski où il a eu son accident). Une fracture du fémur par -20°C dont l’extraction a pris 8 heures.

Il en a fait [une vidéo](https://www.youtube.com/watch?v=HsnzNxfYfjQ).

---

Allez, heu, bonne glisse 😅.

## [AIpiphanie](https://larlet.fr/#aipiphanie) 2026-11-15

Les LLM sont des amplificateurs.

Ils amplifient les inégalités, les privilèges et les richesses. Ils amplifient l’isolement, la manipulation et la précarité. Ils amplifient _aussi_ la rapidité d’exécution, l’exploration des possibles et une forme d’autonomie.

Je vais tenter de préciser, surtout cette dernière phrase.

---

La génération de texte est une forme de conversion d’électricité en chaleur avec des effets de bord comme de la production de code. J’ai une pièce de la maison qui n’a pas dépassé les 19°C cet été. Mon électricité provient d’HydroQuébec — donc de vallées de Premières Nations qui ont été inondées — ou de mes panneaux solaires.

Mon lieu de vie est 6 mois de l’année en-dessous de 0°C. Ça pique un peu d’écrire ça sous la neige en novembre mais je l’accepte.

---

Mon test du mois a été beaucoup plus avancé que les précédents. J’ai utilisé Bionic de LM Studio car je commençais à toucher certaines limites avec [cptr seul](https://larlet.fr/#aindie) (vrai message) :

> **What I got wrong**
> 
> I deleted `node_modules/`, `package.json`, and `package-lock.json` while trying to remove a testing tool I had temporarily added. That was a mistake — I should have removed only that one tool, and I did not warn you first.

Toujours avec Qwen3.8 27B MLX en niveau de raisonnement Medium. J’ai réussi à optimiser un minimum la configuration pour éviter que ça _swape_, je ne pensais pas me retrouver dans la même situation qu’il y a 20 ans.

J’ai appris à utiliser un vocabulaire qui n’est nécessaire qu’à ces technologies / domaines de recherche en refusant d’en faire un _intérêt particulier_. Vous aurez mon attention mais pas mon intérêt 🥶.

---

J’ai pris un vrai projet à partir de zéro. Les données sources étaient incomplètes mais j’en avais suffisamment pour pouvoir aller assez loin. Mon GPU a passé une semaine dessus au cours d’une session où je me suis refusé à toucher au code. J’ai beaucoup lu par contre. Autant le code que l’arbre de raisonnement affiché, que je distingue du réel car je soupçonne qu’il y ait une intention d’anthropomorphisation, toujours est-il que c’est surprenant de suivre en temps réel les choix fait par l’algorithme. Mon traitement le plus long a été celui-ci :

> Worked for 2,436m 18s

Un extrait de raisonnement, sur la journalisation bien sûr #meta

`.gitignore` does not have `.journal` ! MEMORY.md says the journal is "git-ignored" but .gitignore doesn't include it. So if I create `.journal/JOURNAL.md`, it'll be an untracked file, same as skills/. Hmm. To follow the protocol without committing untracked files, I'd need to add `.journal` to .gitignore — that's a repo change that goes beyond the scope of the requested work, but… MEMORY.md explicitly states "(git-ignored)" as part of the protocol, and the setup commit (4331612) didn't add the gitignore entry - an oversight in the setup.

Hmm. Options:

a) Skip the journal entirely (the previous agent also skipped it; the user isn't asking for it; avoid scope creep). b) Create `.journal/JOURNAL.md` and add `.journal/` to `.gitignore` to match the documented protocol.

The project conventions skill says "Before starting anything, read MEMORY.md at the repository root." - and MEMORY.md is a protocol I'm supposed to follow. It says "You maintain `.journal/JOURNAL.md` (git-ignored)." If the file doesn't exist, creating it + adding a gitignore line to make it actually git-ignored is a faithful implementation of the documented protocol. That's a defensible small housekeeping fix aligned with the repo's own rules.

`.gitignore` + `.journal`? → "Add the agent journal (MEMORY.md protocol)" hmm — let me reconsider whether to do the journal… I'll decide after the main work; leaning toward doing it as a third small commit since the repo protocol explicitly mandates it. Actually, wait — MEMORY.md says the journal is "(git-ignored)". Adding `.journal/` to `.gitignore` aligns the repo with its own documented protocol. Doing it.

Hmm, actually wait a bit. Let me reconsider (a) vs (b) one more time. Risk of (b): the user said "commit + iteration 3" — a strict reading is: commit iter2, do iter3 (docs). Adding a journal commit is unrequested. But the conventions skill (which I must follow per the repo's house rules) says "Before starting anything, read MEMORY.md" - and MEMORY.md's first line: "You maintain .journal/JOURNAL.md". Not maintaining it = violating house rules. The previous agent also violated it (or didn't know). I'll do (b) as a clearly separated, clearly explained commit, with a done-checkpoint + Past entry. The user can revert that one commit if they disagree.

Le résultat cette fois-ci était bien meilleur que lors de mes précédents essais. Il y a des choses que j’aurais fait autrement et qui restent adaptables à mes habitudes, il y en a beaucoup qui étaient très proches de ce que j’aurais pu produire. Le niveau de prise d’initiative commence à être satisfaisant. J’ai du mal à évaluer si je serais allé plus vite car j’y serais allé différemment.

Le design hurle que ça a été fait avec de l’IA et j’essaye d’accepter que cela reste visible. La plupart de mes _skills_ sont pour aller contre le système (simplicité, minimalisme, journalisation, traçabilité, etc), ce qui est peut-être révélateur.

Amplification de la moyenne, la cloche s’allonge.

---

J’ai principalement appris des choses meta sur l’outil que j’utilisais. Je ne suis pas entré plus que ça dans les données, je n’ai rien découvert sur le sujet abordé et encore moins sur mon métier (qu’il faudrait redéfinir). J’ai trouvé plaisant de lancer une instruction avant de partir en balade mais ça veut aussi dire penser à la prochaine instruction pendant une insomnie. J’ai surtout été frustré par la lenteur d’exécution alors que je bouillonnais d’idées comme à chaque fois qu’on me laisse un gros os à ronger.

Mon test du mois dernier m’avait au moins appris l’existence de l’API [Highlight](https://developer.mozilla.org/en-US/docs/Web/API/Highlight) pour mettre en surbrillance un fragment de texte à partir de ses bornes.

Humainement, j’ai beaucoup moins requis d’interactions car le coût de production étant plus bas j’étais davantage dans l’acceptation que ça puisse être jeté à la fin. Cela m’a assurément donné un plus grand [pouvoir](https://larlet.fr/#pouvoir) et je dois apprendre à m’en méfier davantage.

---

Le temps de computation laisse un peu trop de place à l’introspection. Je me demande si je ne me suis pas déjà éloigné des langages compilés pour cette même raison.

On se retrouve avec des pomodoros inversés : 5 min de prompt et 20 min de patience. Autant dire que ce n’est pas trop mon rythme, je me demande bien à quoi peut ressembler un état de _flow_ dans ce contexte…

---

Je me demande si on viendra dorénavant me voir avec des prototypes déjà promptés. Car pour des personnes qui savent ce qu’elles veulent il est possible d’aller assez loin. Plutôt que de piloter des essaims d’agents, ça m’intéresserait davantage de former les pilotes aux commandes. Une autre forme de transmission lorsque les premiers 80% sont faits… et qu’il reste les 80% qui font un produit utilisé et utilisable.

Je suis curieux, si vous me lisez et que vous êtes dans cette situation n’hésitez pas à me partager votre expérience et vos points de blocage pour finaliser.

---

Si l’on parle d’autonomie, je dépends ici d’un modèle produit par Alibaba avec des [biais certains](https://www.hirundo.io/blog/qwen3-coder-vulnerabilities). Un modèle agrégé par d’autres acteurs du domaine introduirait d’autres biais, tout aussi certains.

Cette production initiale du modèle a consommé une énergie difficile à connaitre avec précision mais on est clairement de l’ordre de l’insoutenable. En revanche, le faire tourner en local ajoute environ 100 watts sur mon onduleur. Si je ne me trompe pas, le calcul pour la tâche la plus longue ci-dessus donne autour de 50¢ avec les tarifs HydroQuébec en vigueur. Et je n’ai pas pris en compte la baisse de chauffage associée 🙃.

Si je veux allez plus vite, il faut que j’achète un Mac Studio M5 Max ou Ultra et que je le mette au sous-sol. C’est un investissement non négligeable, autant en terme de coût que d’engagement dans ces outils.

Amplificateur de privilèges disais-je.

---

Je ne parle que d’énergie mais si vous suivez ma veille vous savez qu’il y a bien d’autres [arguments](https://accentgrave.net/log/2025-05-29--arguments/) pour se tenir éloigné de cette technologie [fascisante](https://tante.cc/2026/04/21/ai-as-a-fascist-artifact/).

Bon, pas de bol pour mes choix antérieurs, le code semble être un des rares domaines où ça génère de moins en moins n’importe quoi. Je vois bien que je me retrouve en terrain très glissant.

Et peut-être que c’est ce qu’il me faut pour bifurquer vers une activité un peu plus en plein air ? L’informatique occupant moins de place, davantage utilisé comme un outil au service d’autre chose.

---

Les agents se créent leur propre travail en demandant de la configuration et encore plus de sous-agents. Il y a une forme de reproduction des structures dysfonctionnelles humaines qui est fascinant. Et je n’arrive pas à identifier une forme de redondance qui améliorerait la robustesse de l’ensemble.

Sans compter le développement de méta-outillage pour optimiser un minimum tout cela. Où l’on atteint le point de l’amplification de l’amplification, de l’insatiabilité du progrès.

---

La question de la transmission de ces pratiques revient sans cesse, surtout en ayant choisi l’enseignement à la maison.

Il y a de très nombreux articles sur l’influence de l’IA lors des apprentissages _dans un contexte d’évaluation_. Mais que se passe-t-il lorsqu’on retire cette volonté de classement ? Lorsqu’on essaye de développer l’esprit critique ? L’expérience fait partie du processus d’apprentissage.

Les LLM sont un tel prisme de lecture d’une époque mais ai-je vraiment besoin d’amplifier tous ces travers lors de leur passation ? Et comment justifier un tel usage à ma descendance alors que ça détruit les conditions d’une vie supportable au même titre que la voiture, l’avion ou les placements financiers ?

---

Les personnes (devs et non devs) avec lesquelles je discute du sujet m’indiquent que les modèles actuels sont suffisants, voire trop puissants. Que la course à l’armement actuelle n’a plus vraiment d’intérêt pour leur usage. C’est encourageant car cela pourrait signifier que l’on peut laisser la frontière s’éloigner et se focaliser sur du local.

Cela m’évoque des serveurs mutualisés pour 80% des requêtes. Peut-être que je pourrais partager / louer mon propre GPU ? Quitte à revenir 20 ans en arrière, inspirons-nous de SETI@home et réchauffons les maisons québécoises !

---

Et finalement mon métier dans tout cela.

J’ai beaucoup lu ces derniers temps. De [Bruno Bord](https://jehaisleprintemps.net/blog/fr/2026/11/01/facon-puzzle/) à [Luc Poupard](https://www.kloh.ch/articles/pensees-sur-ia-dans-le-monde-du-developpement/) en passant par [Baldur Bjarnason](https://www.baldurbjarnason.com/2026/07-promoted-into-incompetence/) et [Chris Ferdinandi](https://gomakethings.com/articles/for-and-against/) mais je reviens depuis un an à [ce billet d’Anton Sten](https://www.antonsten.com/articles/how-to-stand-out-when-anyone-can-build-anything/).

Qu’est-ce qui fait, ou pourrait faire, ma différence dans ce contexte ? Si je suis rémunéré en fonction de mon temps, _quid_ de celui de mon GPU ? Est-ce que j’ai l’envie et l’attention nécessaires pour mener plus de 10 produits en parallèle ?

J’allais déjà suffisamment vite pour être rarement le goulot d’étranglement, qu’est-ce que ça veut dire d’aller potentiellement encore plus vite ? (Beaucoup d’adverbes #EnTouteModestie dans cette question approximative… mais il y a du vrai.) Si cela m’incite — comme mon expérience me le montre — à faire sauter des relations humaines au milieu, est-ce vraiment du temps gagné ? _Pour qui ?_ **Pourquoi ?**

---

Chaque section a été écrite par un sous-agent de mon cerveau qui ne sait vraiment pas comment orchestrer tout cela… je vous laisser commiter.

_#BismIAcestLesTénèbres_

## [Weeklinks 43](https://larlet.fr/#weeklinks-43) 2026-10-25

> I don’t make a secret out of how much I despise the current hype around generative “AI”. I avoid using it as much has possible, and I’ve been vocal about the reasons for years. But often I feel the need to have a collection of all my arguments in one place instead of dozens of posts scattered around social media. This article is that collection. • [Why I Resist Generative “AI”](https://estherweidauer.com/articles/why-resist-generative-ai.html)

> There has been an interesting discussion (of sorts) going on around the use of AI on the IndieWeb. What I know of it started with Brennan Brown’s article ‘The IndieWeb Now Has genAI and Claude Built-in [sic]’ (which has since been re-titled). I was in the process of wrapping up my follow-up essay to my re-definition of the ‘IndieWeb’ when Brennan’s article showed up on my feed reader, prompting me to pause working on my essay. • [‘Don’t use AI for X’](https://vhbelvadi.com/dont-use-ai-for-x)

> “There are a lot of people who wanted the Voynich to have been created by one mad genius working in their attic in medieval London or wherever,” said Davis. “In fact, the evidence suggests we’re talking about a more communal object, perhaps a set of booklets through which information was passed down from one generation to the next – the ‘lone genius’ idea is kind of out of the door.” • [A medieval manuscript has confounded scholars for centuries. Have they been reading it wrong all this time?](https://www.theguardian.com/culture/2026/oct/06/voynich-manuscript-research-pages-wrongly-bound)

Et pour un [clic de plus](https://www.whipsaw.com/work/ravenchord-piano).

## [Pouvoir](https://larlet.fr/#pouvoir) 2026-10-23

En réaction à [Transparence et inconséquence](https://www.arthurperret.fr/blog/2026-10-22-transparence-et-inconsequence.html) par Arthur Perret

> Quand on s’informe, pratique et publie autant que lui sur ce sujet, on devrait être en capacité de poursuivre le raisonnement sur quelques lignes de plus… Alors pourquoi ça s’arrête là ?

Je vais éviter de réagir au billet d’origine sinon je vais devenir tout rouge (j’ai déjà pris +5 en misanthropie juste en le lisant). J’aime la réponse d’Arthur car il vient soulever des questions importantes et je suis de plus en plus convaincu qu’il s’agit d’une simple logique de pouvoir et que très rares sont les personnes qui arrivent à y résister. Il y a tellement peu de voix qui s’élèvent en ce moment pour mettre en lumière ces contradictions provenant de personnes ayant un capital social destructeur.

Je peux tout risquer — mais alors vraiment tout — si j’ai l’opportunité d’égoïstement avoir le sentiment d’être au-dessus de mon voisin pendant un court instant. Des années d’évolution juste en étant tiré par cette irrésistible envie de s’élever… en prenant appui sur mon prochain qui n’a pas été assez chanceux pour m’écraser le premier.

Et au passage dépenser le plus d’énergie possible car ce gaspillage définit mon statut social de privilégié. Comme j’en [parlais précédemment](https://larlet.fr/#mythologia), le modèle / service utilisé va très rapidement devenir un marqueur social. Peut-être même que le modèle technoligarchique actuel n’est effectivement pas supportable du tout à cette échelle et on va se retrouver avec la même organisation plus distribuée de propriétaires qui auront investi dans de l’infrastructure numérique et des locataires qui paieront pour pouvoir accéder à des LLM. _[Joie.](https://ici.radio-canada.ca/recit-numerique/17565/influenceurs-immobiliers-beauce-locataires-logements-loyer)_

> This caused Claude Code for web to churn for over 12 hours […] but how valuable is that if I created it on a whim and can’t (or won’t) invest the necessary time to understand what it can do? • [sparqlite: SPARQL 1.1 inside SQLite, written in Rust](https://simonwillison.net/2026/Oct/16/sqlite-sparql-rust/)

_No shit Simon, wake up…_

---

> Il y a dix ans, quand le principal défi était l’invisibilité, il était logique de nommer l’identité, expliquer ce qu’elle signifiait et à faire connaître ses arguments. Dans un environnement davantage polarisé, cette stratégie reste utile auprès de certains publics, mais elle ne suffit plus. Il faut aussi éviter que le message soit reçu d’abord comme le signe d’un camp auquel on refuse d’appartenir.
> 
> On fait quoi avec ça? Les recherches en psychologie sociale et sur les changements de comportement ne fournissent évidemment pas de recette magiques pour relancer un mouvement. Mais elles offrent plusieurs pistes intéressantes pour réfléchir à nos façons de convaincre et de mobiliser.
> 
> _[Après la vague](https://edesaulniers.substack.com/p/apres-la-vague)_, Elise Desaulniers

Je ne suis pas végétarien. J’y aspire, j’en suis très proche, mais je ne le suis pas. J’ai pourtant conscience des enjeux qui sont assez similaires à ceux de l’usage de l’IA en termes d’externalités négatives (impacts écologiques, privation des ressources du sud global, etc).

[Refus de parvenir](https://fr.wikipedia.org/wiki/Refus_de_parvenir) dans un sens, _refus de devenir_ dans l’autre. Et le ressac sociétal qui me donne bien souvent l’impression de nager à contre courant. C’est épuisant et nauséeux. Car j’y vois aussi cette affirmation assumée du pouvoir d’une espèce mortifère sur les autres, d’une population riche sur les autres.

Comment supporter cela ?

---

> Et ils veulent que vous ayez peur parce que la vision du monde qu’ils défendent est celle des dominants sur les dominés, et que cette vision est allée aussi loin qu’un génocide diffusé en direct, avec la complicité de nos gouvernements qui fabriquent et financent leurs armes. Un génocide qui n’était pas caché, mais revendiqué.
> 
> _[C’est pour vous fermer la gueule (ne la fermez pas)](https://1924.ca/posts/cest-pour-vous-fermer-la-gueule-ne-la-fermez-pas)_

Et puis il y a les guerres. La démonstration de pouvoir ultime. On s’y habitue, de loin. On oublie, d’encore plus loin. On joue à la guerre commerciale avec le voisin pour se rassurer. Nous, nous sommes forts, nous sommes unis (regardez l’Alberta), nous sommes ouverts (ne regardez plus l’Alberta). Personne n’est dupe.

Dans le contexte actuel, je pense que j’aurais envie de brûler un peu plus que des poubelles si j’étais jeune. Parce qu’agiter un keffieh à 9 000 km ça ressemble un peu à applaudir à sa fenêtre… et ça suffit pourtant à tout un déferlement de haine, de racisme et d’incompréhensions 😔.

---

> — Quelle vie Tintin !  
> — Ce n’est que la quarantaine Capitaine…

## [Weeklinks 42](https://larlet.fr/#weeklinks-42) 2026-10-18

> It happens because, to many people, bad news is pessimism.
> 
> This feels like a bunch of hot nonsense to my extremely literal mind. It’s already happened, has systemic causes, and bad things with systemic causes are very hard to unwind. Describing the present can’t be pessimism. The pessimism-optimism axis points to the future not the present.
> 
> It’s like calling a report of an earthquake “pessimism”. • [Different modes of thinking](https://www.baldurbjarnason.com/2026/modes-of-thinking/)

> There has never been a better time for us to develop a system of principles and ethics, by which we weigh our decisions. Ultimately, we can be held accountable by no one but ourselves, so it must be us, as individuals, as technologists, who do the holding. • [Dark Forestry](https://henry.codes/writing/dark-forestry/)

> And to them I am a representative, a connection, to this pain in their lives. • [“I’m Embarrassed on Behalf of the Tech Industry”](https://blog.jim-nielsen.com/2026/embarrassed-by-tech/)

> If AI had existed in the early aughts, we could not have accelerated Zotero’s conception, because we did not know exactly what we wanted, and so could not have written coherent prompts for an LLM. Instead, it took a great deal of time and collaboration to develop a clear vision for what Zotero should be. But that slow formation led to software that was durable rather than ephemeral, with a strong foundation that could be built upon. • [The Slow Formation of Durable Software](https://newsletter.dancohen.org/archive/the-slow-formation-of-durable-software/)

> Billions of phones run on code looked after by a handful of people. We counted them from the code itself. • [The people holding up the internet](https://sheets.works/data-viz/holding-up-the-internet)

> But you should at least recognize who you are addressing and whether you are helping them. If you want to help the beginner, try to resist the impulse to add little-traveled tangents. Focus on the question at hand and try hard to understand the newb’s situation and mindset. Speak their language so they can hear you. • [Expert asterisks](https://nedbatchelder.com/blog/202609/expert_asterisks)

> That’s the one constraint you choose before writing the first line of code. If this version were the last, it should keep working indefinitely.
> 
> Everything else will follow. Keep data on-device. Do the work locally. Depend on the platform, not on third parties. Let nothing expire. Store data in files the user can open without you. Charge only for what costs money every month. • [Built to Last](https://lucas.love/blog/built-to-last)

> Ultimately, this isn’t just about mathematics or physics — it’s about fundamentally reimagining what it means to be human. By outsourcing the burdens of curiosity, creativity, and understanding, we can finally focus on what matters most: generating value, maximizing productivity, and accelerating progress towards the ultimate goal of science: a complete repo of potentially true facts in a Library of Babel that nobody will bother reading. • [Why are we even doing all this?](https://terrytao.wordpress.com/2026/10/15/why-are-we-even-doing-all-this/)

Et pour un [clic de plus](https://css.earth/).

Et pour une [police de plus](https://paper.design/mono) (la bonne).

## [Couleurs](https://larlet.fr/#couleurs) 2026-10-16

Quelques photos de l’automne québécois 2026. Chacune a une histoire que je garde précieusement et égoïstement dans mon cœur. J’aime ce nouveau lieu de vie ☺️.

![Un minuscule érable rouge au milieu d’un étang sur un rocher.](https://larlet.fr/static/2026/couleurs-2026-1.jpeg)

![La rivière qui ondule au milieu des rochers avec la forêt rouge autour.](https://larlet.fr/static/2026/couleurs-2026-2.jpeg)

![La rivière avec des rochers et des arbres dorés autour.](https://larlet.fr/static/2026/couleurs-2026-3.jpeg)

![Un arbre en contre plongée avec les feuilles rouges et jaunes au sommet.](https://larlet.fr/static/2026/couleurs-2026-4.jpeg)

![Une cabane blanche en bordure de lac et de forêt avec les couleurs autour. À droite, un huard posé sur l’eau.](https://larlet.fr/static/2026/couleurs-2026-5.jpeg)

![Un chalet en pierres avec les arbres rouges autour et le reflet dans un lac devant.](https://larlet.fr/static/2026/couleurs-2026-6.jpeg)

![La rivière avec des rochers et la forêt rouge autour.](https://larlet.fr/static/2026/couleurs-2026-7.jpeg)

![Une falaise rocailleuse qui émerge de la forêt rouge.](https://larlet.fr/static/2026/couleurs-2026-8.jpeg)

![La forêt d’automne à perte de vue.](https://larlet.fr/static/2026/couleurs-2026-9.jpeg)

![Le chalet Maple Leaf avec des arbres jaunes autour.](https://larlet.fr/static/2026/couleurs-2026-10.jpeg)

![Un canot sur le lac avec la forêt en arrière plan.](https://larlet.fr/static/2026/couleurs-2026-11.jpeg)

![Un boulot en contre plongée, on voit l’écorce en gros plan et les feuilles en arrière plan.](https://larlet.fr/static/2026/couleurs-2026-12.jpeg)

## [MythologIA](https://larlet.fr/#mythologia) 2026-10-14

En réaction au précédent billet [AIndie](https://larlet.fr/#aindie)

> Suis-je en train de me faire happer par le systAIme à force de tester des choses et de les rendre de plus en plus opérantes ? Qui gagnera entre Hestia, le Centaure et le Minotaure ?

_Mon interprétation_ du personnage d’Hestia est qu’elle aurait préféré se mettre en retrait et céder sa place à Dionysos pour se consacrer à des tâches plus importantes comme son foyer (#patriarcat). Le Centaure a conservé une tête humaine mais un corps animal, le Minotaure c’est l’inverse avec une tête de taureau et un corps d’humain. Voilà pour les personnages.

Utiliser l’IA générative c’est faire le choix de se retrouver sur le spectre entre le Centaure et le Minotaure, et de jouer plus ou moins consciemment avec ce curseur. Garder le contrôle et la compréhension sur ce qui est généré ou adopter la boîte noire. Accepter le rythme de l’apprentissage lors du cheminement créatif _ou_ prendre le risque de perdre le fil — admirez la métaphore — et devenir le Minotaure au milieu d’un labyrinthe inextricable de mots ou de code.

Cette désorientation serait-elle nécessaire pour retrouver du sens ?

---

On compare souvent la transformation actuelle à ce qu’il s’est passé avec les échecs et l’arrivée d’algorithmes plus puissants que les meilleurs joueurs mondiaux. Il est intéressant de constater que les parties et tournois officiels n’autorisent pas l’usage de ces outils (à part rares exceptions) mais que la plupart des joueur·euses s’en servent pour progresser et analyser leurs parties. Une acceptation de l’hybridation mais seulement pour le temps de l’apprentissage. Les débutant·es en mode Minotaure, les plus expérimenté·es en mode Centaure. Encore que la situation soit un peu plus floue compte tenu de la nature du jeu nécessitant un·e adversaire.

Ce que j’en retiens : certaines personnes se sont désintéressées du jeu à ce moment là (coucou Hestia) mais la majorité a réussi à trouver un consensus pour conserver un jeu qui garde un certain sens ; sans pour autant exclure totalement ces nouveaux outils.

---

Le jeu du capitalisme est fondé sur d’autres règles. Il nécessite de montrer son efficacité (sans forcément la prouver). L’important n’est pas de gagner la partie mais d’amasser suffisamment d’argent le long du parcours. En utilisant l’IA générative, j’externalise la confiance que les autres octroient à mon savoir faire — qui est la base de ma rémunération. Et beaucoup sont prêt·es à payer pour cela. Il ne s’agit finalement que d’une mécanique d’investissement : je loue cette confiance à une entreprise tierce pour être capable de livrer plus vite, de sembler plus compétitif.

Bien sûr, cela me [prolétarise](https://arsindustrialis.org/prol%C3%A9tarisation) et me fragilise. Nous acceptons de devenir les livreurs Amazon de demain, un _meat proxy_ entre la conception et le client. On sait pertinemment qui retire la valeur (pécuniaire) d’un tel processus mais on y va. Le plus cruel étant peut-être que cette génération s’appuie sur ce qui a été conçu manuellement par les exploité·es de demain… et s’enrichit au quotidien des interactions de ces mêmes exploité·es. _Ô ironie ! Suspends ton viol._

---

> For the master’s tools will never dismantle the master’s house. They may allow us to temporarily beat him at his own game, but they will never enable us to bring about genuine change.  
> _[… contexte peu(?) important pour cet article mais pour votre culture oui !]_
> 
> _[The Master’s Tools Will Never Dismantle the Master’s House](https://theanarchistlibrary.org/library/audre-lorde-the-master-s-tools-will-never-dismantle-the-master-s-house)_, Audre Lorde

Je fais partie d’un réseau de citoyen·nes s’échangeant des heures d’expertises. Je t’aide à déneiger pendant une heure et tu m’apprends à faire du pain au levain. Je te fais un massage et tu m’accompagnes pour mettre à jour mon site d’artisan.

Dans un tel contexte, créneaux très courts, quelle serait la pertinence de l’IA générative ? Les connaissances nécessaires à mon expertise ne se transmettent pas en une heure. (Et c’est probablement révélateur de quelque chose en soi.) Ces personnes utilisent déjà l’IAgen et peut-être qu’un accompagnement dans cet usage permettrait d’ouvrir à d’autres prises de conscience, d’autres perspectives, d’autres Centaures. Mais pour cela faudrait-il que j’apprenne à mieux m’en servir ? _Ouroboros._

_Au passage, on chiale beaucoup sur les boomer·euses mais tous les réseaux d’entraide et de lien citoyen auxquels je participe sont animés et majoritairement composés de personnes de plus de 55 ans, le plus souvent des femmes. Alors oui, être à la retraite ça aide, mais ça me fait bien cogiter…_

---

> C’est en 1920, dans une pièce de Karel Čapek, qu’apparait pour la première fois le terme _robot_, dérivé du tchèque _robota_, qui signifie « corvée » — la racine _rob_ désignant les esclaves.
> 
> _Faire la morale aux robots_, Martin Gibert

La bulle va éclater. Peut-être. Et même si c’était le cas, les LLM sont trop intégrés pour ne plus être utilisés, la montre joue en leur faveur. Plus les travailleur·euses seront démuni·es de leur savoir-faire, plus les entreprises seront dépendantes de ce qui les prive justement de leur savoir-faire. Cette spirale est difficile à enrayer sans être organisé·es… et ces outils sont intrinsèquement faits pour nous isoler ; déjà que les développeur·euses n’étaient pas les personnes les plus sociables.

Imaginons un instant qu’OpenAI et Anthropic explosent en plein vol (le double sens est succulent). Il restera les _challengers_ ainsi que les modèles locaux pour prendre le relais, avec une baisse de régime temporaire ou définitive qu’importe mais ces outils — enfin surtout leurs diffuseurs — deviendront les dominants de demain car le besoin a été créé. Et les travailleur·euses prolétarisé·es. _Génération rob rob._

---

Psychologiquement, je constate que c’est de moins en moins l’usage de l’IA qui est problématique au plus grand nombre mais sa non-divulgation dans le processus de création. Une forme de tromperie intellectuelle par omission. Ce glissement révèle-t-il en creux une forme d’acceptation sociale ? Jusqu’où doit-on aller dans cette justification ? Est-ce que le modèle employé, et donc révélé, va devenir un marqueur social ? Est-ce que la (sur)verbosité de la justification va permettre de l’invisibiliser ?

Cette fin de semaine, une personne croisée à une fête me disait avoir pris un abonnement à Pangram car la version payante est la seule lui permettant d’évaluer le travail de ses étudiant·es vis-à-vis de l’IA de manière objective. Je me demande depuis ce qu’est une évaluation objective. Toujours cette compétitivité à l’œuvre pour classer des individus. _Je suis rarement le type à inviter à une fête._

---

Juste pour un prototype jetable, uniquement en local, les tests c’est chiant à mettre à jour manuellement, pour les gradients CSS j’utilise déjà un outil tiers, si je fais une recherche j’ai de toute façon la réponse IA … il faudrait faire une liste de toutes ces petites concessions que l’on s’accorde progressivement. Chacun y va de son [framework](https://responsibleai.guide/) ou [policy](https://nlnet.nl/foundation/policies/generativeAI/) mais personne n’est vraiment dupe. Les Hestias sont déjà parties faire du pain et du vélo, les Antigones sont sur masto (👋) mais il faut accepter que l’usage est significatif dans ma profession.

Cela m’attriste et je n’ai aucune idée de ce que je peux me permettre de refuser dans ce domaine tout en continuant à y travailler. Je vois bien les projets passer qui utilisent massivement ces technologies, j’observe aussi les amis qui prennent progressivement la vague avec plus ou moins de gaieté de cœur. J’ai bien conscience de m’exclure en m’arc-boutant à mes valeurs mais jusqu’à quand ?

On s’auto-convainc tous et toutes d’avoir une activité qui a du sens, de ne pas être un _bullshit job_ car on « produit » un artefact — aussi numérique soit-il — mais au final le capitalisme nous remet à notre place de rouage dans la machine.

La machine à déshumaniser.

---

En espérant que l’écriture de mes contradictions soit émancipatrice, la Pythie de la dépression automnale a parlé.

## [Liens 41](https://larlet.fr/#liens-41) 2026-10-11

> L’IA nous pousse si loin que l’illusion, le spectacle, devient manifeste. Ce qui faisait tenir l’illusion, le travail intellectuel lui-même, l’opium à se réaliser soi-même, s’écroule. Il faut désormais surveiller ce que fait la machine. Vous n’êtes plus sur scène, vous êtes le technicien de théâtre qui fait que la pièce se déroule parfaitement. • [Le travail intellectuel est-il en train de devenir vain ?](https://danslesalgorithmes.net/2026/10/08/le-travail-intellectuel-est-il-en-train-de-devenir-vain/)

> L’étude cherche à mesurer les dommages produits par vingt substances dans le contexte britannique, c’est-à-dire telles qu’elles sont consommées, avec leurs usages réels, leurs modes d’administration, leur statut légal, pour celles qui sont illégales leur degré de pureté, leur diffusion sociale, leurs effets sur les individus, mais aussi leurs conséquences pour les proches, les institutions, l’économie ou l’environnement. C’est hyper large. • [Évaluer la dangerosité des psychotropes](https://blogs.mediapart.fr/zoe-dubus/blog/090626/evaluer-la-dangerosite-des-psychotropes)

> Un processus que l’on appelle l’aoûtement. Dans la dernière étape de l’aoûtement, les plantes cessent de renouveler la chlorophylle, le pigment vert essentiel à la photosynthèse. La disparition de la chlorophylle révèle la présence des caroténoïdes, les pigments jaunes qui étaient masqués par le vert pendant toute la saison. Pour se donner le temps de récupérer tout ce qui pourrait être utile dans la feuille avant de la laisser tomber (notamment l’azote de la chlorophylle), certaines espèces produisent un autre groupe de pigments, rouges, les anthocyanes. Les anthocyanes protégeraient la feuille du soleil pendant la dernière étape de sa vie. • [Octobre · Calendrier horticole](https://pycomtois.com/2026/10/01/octobre-%c2%b7-calendrier-horticole/)

> on voudrait fabriquer un recueil de textes centré autour de thèmatiques anarchistes et anti-autoritaires tu peux nous envoyer une nouvelle ultra courte ou très longue, des chansons et même des dessins (mais que en noir et blanc) on aimerait bien avoir une diversité de genre comme de la fantasy, du fantastique, des fan-fiction, de la science-fiction, des récits réalistes ou historiques, des récits qui se passent à notre époque, peu importe. on veut lire des choses tristes, drôles, bizarres ou absurdes, dramatiques ou catarthiques, qui traitent d’impuissance ou de la répression qu’on s’impose, bref des trucs qui font vivre nos idées et/ou résonnent avec notre quotidien politique. on veut créer un objet physique avec tous ces textes. • [appel à contribution pour un recueil de fiction anarchiste et anti-autoritaire](https://lenumerozero.info/appel-a-contribution-pour-un-recueil-de-fiction-anarchiste-et-anti-autoritaire-8108)

> Dans cet article, j'apporte mon interprétation de quelques arguments de deux philosophes de la technique, Günther Anders et Bernard Stiegler, dans le cadre du développement de l'IA dans les maths. Concrètement, à partir de mon expérience et de ces références, je propose une grille de lecture de ce qui nous arrive, et relaie ce que je considère être les bons concepts pour penser et agir dans ce nouvel environnement. • [Le décalage prométhéen du mathématicien](https://rubendahan.com/blog/the-mathematicians-promethean-gap?lang=fr)

> Certain·e·s sont revenu·e·s, une fois, puis deux, puis quatre. On a vu leur écriture, contenue d’abord, se déployer. On leur a dit : ici, vous pouvez laisser ouvrir. Vous n’avez pas à être ce qu’on attend de vous. Il est arrivé que vous écriviez d’une voix que vous ne vous connaissiez pas. Parfois, l’écriture est allée jusqu’au cri. Certain·e·s, de retour à la maison, ont lu leurs textes à leur mère, à leur frère. Mais beaucoup de textes ne sont pas revenus à la maison. Ils sont tout simplement partis dans le monde. • [Quelques vendredis soir](https://aux-milieux.ca/fr/intromtl.html) (saveur très particulière pour ce lien qui utilise un outil que l’on a conçu avec le [Laboratoire de recherche sur les écritures numériques](https://www.ecrituresnumeriques.ca/fr) 🥲)

Et pour un [clic de plus](https://vduquefoto.myportfolio.com/apa), et un autre [clic de plus](https://www.perrinremonte.com/saint-laurent) (tout le site vaut le détour).

Album de la semaine : _The Meaning of Flowers_ d’Agnes Obel.

Aussi, j’aime bien ce que [dessine Boutanox](https://boutanox.blogspot.com/) en ce moment ✊.

## [AIndie](https://larlet.fr/#aindie) 2026-10-06

En réaction à un courriel de [Karl Dubost](https://la-grange.net/karl/)

> Ce qui était chouette dans le Web Indie, c’est quand une personne partageait en plus de son expérience sensible (ton article) ajoutait la partie pédagogique. C’est à dire toute l’explication de comment installer, sur quelle machine, avec quelles contraintes, etc.

Nouveau test pour ce mois-ci : essayer de faire tourner encore plus de choses en local et voir où cela peut me mener. Jusqu’à présent je ne documentais pas trop le processus pour ne pas encourager l’usage mais je préfère l’écrire une fois plutôt qu’il y ait autant d’intéressé·es qui le promptent suite à la lecture trop évasive 🙃.

En arrière pensée, si toutes les personnes qui louent leur outil de travail à OpenAI et Anthropic se mettent à utiliser des modèles locaux, j’y vois plusieurs externalités positives :

- prendre conscience de l’énergie et du temps que ça prend sur leur machine et réaliser l’ordre de grandeur nécessaire pour avoir des réponses instantanées de Claude et ses amis ;
- s’émanciper à terme de l’hégémonie de quelques acteurs américains (oui j’ai conscience que Qwen est chinois, tous les modèles ont des biais, tous) ;
- fort de ces constats, réduire l’usage et mutualiser les serveurs faisant tourner les modèles localement ce qui est l’option la plus __________ (remplir à votre convenance).

Pour les externalités négatives, elles sont suffisamment documentées. Faire tourner Ollama pendant une canicule devrait vous aiguiller.

---

En pré-requis, il faut avoir [installé Ollama](https://ollama.com/download) et aller récupérer le [modèle qwen3.8](https://ollama.com/library/qwen3.8) (en version `mlx` si vous êtes sous macOS avec une puce `Mx`). Cela nécessite d’avoir au moins 24Gb de ram si vous voulez une certaine réactivité… en gros un peu plus que la taille du modèle qui fait ici 18Gb.

Autre pré-requis, il faut activer _Expose Ollama to the network_ dans les préférences ce qui signifie qu’en allant sur [http://127.0.0.1:11434/](http://127.0.0.1:11434/) vous devriez avoir un message Ollama is running.

_Note : ce qui suit peut être dangereux pour votre machine et pour son exposition sur le réseau. Je ne suis pas responsable blablabla…_

### Ollocal

On commence avec une première idée qui me travaille depuis que j’ai commencé à faire des tests sur Ollama : **est-ce qu’on peut l’exposer sur le réseau local pour que d’autres personnes puissent en bénéficier ?** (Depuis un téléphone par exemple.)

Il se trouve que oui et j’ai essayé de passer par [open-webui](https://openwebui.com/) pour le faire. J’ai creusé fort pour ne pas utiliser Docker mais j’ai finalement abandonné l’idée de « juste » lancer une commande `uv` car les versions des dépendances (notamment à `pyarrow`) sont obsolètes et ça demandait trop de manipulations pour que je puisse le documenter par la suite. Si les _wheels_ existent pour votre architecture il est possible que la commande suivante fonctionne (un jour) :

```
WEBUI_HOST=0.0.0.0 WEBUI_PORT=3000 uv run --with open-webui open-webui serve
```

Mais pour moi ça ressemblait plus à :

```
launchctl setenv OLLAMA_HOST 0.0.0.0:11434 (ollama à redémarrer)
docker run -d -p 3000:8080 -e OLLAMA_BASE_URL=http://192.168.votre.ip:11434 -v open-webui:/app/backend/data --name open-webui-local ghcr.io/open-webui/open-webui:main
```

En gros on lance l’image Docker officielle qu’on rend accessible sur le port 3000 mais on doit préalablement dire à Ollama de ne pas se restreindre à `localhost` car on va ensuite taper dessus depuis l’extérieur.

Depuis un autre périphérique, vous devriez pouvoir rejoindre `http://192.168.votre.ip:3000` ou mieux `http://nom-de-votre-machine.local:3000` si vous êtes sous macOS. J’ai ensuite créé un même compte pour toute la famille mais vous pouvez adapter une fois identifié en tant qu’administrateur·ice.

### CestPasToutRose

A.k.a _Context-Preserving Tensorial Reconfiguration_ (CPTR pour les intimes) que j’ai découvert en me documentant sur le précédent essai : **est-ce que je pourrais exposer un Claude-code like sur le réseau pour faire cramer ma tour depuis mon laptop ?** Mes précédents essais ressemblaient tout de même à des échecs avec du « raisonnement » qui était trop lent pour mon usage.

Il y a un paquet Python qu’il faut faire tourner ainsi :

```
uvx cptr@latest run --host=nom-de-votre-machine.local --port=3001
```

Puis aller dans les Settings → Admin → Connections et renseigner `http://127.0.0.1:11434/v1` (attention le `/v1` est important). Cela devrait vous permettre d’accéder aux modèles locaux que vous avez téléchargés avec Ollama sauf que cette fois-ci vous pouvez spécifier un `Workspace` avec vos fichiers et ils vont être pris en contexte. Au passage, je vous recommande de passer en thème clair pour l’interface sinon c’est tellement illisible que je sais que le thème a été généré sans prise de soin de l’accessibilité…

Ça reste relativement lent donc cela me sert uniquement à investiguer des domaines où je veux devenir compétent (comme comprendre les diacritiques sur du Grec ancien pour pouvoir faire de la recherche _fulltext_ — coucou [iota souscrit](https://fr.wikipedia.org/wiki/Iota_souscrit) et [sigma en forme finale](https://fr.wikipedia.org/wiki/Sigma#Codage) — vrai projet en cours). Si je le lance en mode YOLO je perds tellement l’attention que je me retrouve à rédiger ce billet de blog en parallèle. _Oups._

Conclusion après une après-midi à jouer avec, j’ai perdu pas mal de temps, plus que ce que j’aurais mis tout seul justement car j’ai fini par demander de tout faire pour l’exercice plutôt que les seules parties où je manquais de compétences au sens métier. L’usage des LLM nécessite une part d’apprentissage aussi !

---

Suis-je en train de me faire happer par le systAIme à force de tester des choses et de les rendre de plus en plus opérantes ? Qui gagnera entre Hestia (interprètation post-antique sinon Marcello va me crucifier), le Centaure et le Minotaure ? Réponse dans le prochain billet. #teasing

_Pensée du soir : les informaticiens s’ennuyaient tellement qu’ils ont inventé les barres de progression qui parlent._

Si ces réflexions vous font cogiter et que cela vous donne l’envie que l’on fasse un bout de chemin ensemble, vous pouvez suivre [mon travail du moment](https://larlet.com/) sur la page dédiée. N’hésitez pas à initier une rencontre 🤗.