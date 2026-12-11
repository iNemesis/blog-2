---
title: "Pimp my harness : AGENTS.md, skills et hooks pour fiabiliser votre agent"
date: 2026-12-05
tags:
  - ai
image: /images/harnais.png
---

Votre agent a encore importé un repository dans un controller, cassé deux tests et laissé du lint rouge. Vous corrigez, vous lui rappelez la règle, et la semaine suivante il recommence. Le problème n'est pas (seulement) le modèle : c'est ce qu'il y a autour.

Vivek Trivedy l'a résumé sur le [blog de LangChain](https://www.langchain.com/blog/the-anatomy-of-an-agent-harness) :
> « Agent = Model + Harness »  
> « If you're not the model, you're the harness »

Un harnais est le programme qui fait tourner la boucle : il envoie le contexte au LLM, lit sa réponse, exécute les outils qu'il demande et garde l'historique. Codex, Claude Code ou Pi sont des harnais de base.

On configure ces harnais pour les transformer en chaînes de production, qui prennent des spécifications en entrée pour produire des merge requests en sortie. L'objectif est de cadrer ce que produit votre LLM, et ainsi réduire votre présence dans sa boucle.

Si vous arrêtez votre lecture ici, retenez au moins la règle la plus importante de cet article, la boucle erreur → garde-fou :
> Chaque fois que votre agent fait une erreur, ajoutez le garde-fou qui l'empêche de revenir : un hook si l'erreur se détecte par un script, sinon une ligne dans `AGENTS.md`.

## Transformer du texte en actions

![Le LLM ne sait produire que du texte](/images/llm.png)

Un LLM prend du texte en entrée et génère du texte en sortie (j'omets les LLM multimodaux par facilité). Donc un LLM qui fait des actions, ça n'existe pas. La seule chose qu'on peut faire, c'est donner plus de contenu en entrée (du contexte), et analyser ce qu'il en sort.

Pour qu'il y ait de l'action, les harnais décrivent leurs outils dans le contexte, par exemple : « tu peux lire des fichiers en répondant `{"tool": "read", "args": "filename"}` ». Quand le LLM répond avec ce JSON, le harnais le repère, exécute la lecture du fichier, puis renvoie le contenu au LLM dans le message suivant. Les modèles sont désormais entraînés pour générer ce JSON et utiliser ces outils.

Chacun de ces harnais propose plusieurs fonctionnalités :
1. un historique de chat (oui, ce n'est pas natif pour un LLM) ;
2. des outils (écriture et lecture de fichiers, commande bash, recherche web, sous-agent) ;
3. un system prompt (les règles de base « sois concis », « l'utilisateur est sur Windows », « fais un résumé quand tu as terminé de coder », par exemple pour [Zed](https://github.com/zed-industries/zed/blob/main/crates/agent/src/templates/system_prompt.hbs)) ;
4. des hooks (du code qui se déclenche à certains moments du cycle de vie de votre conversation, par exemple avant ou après un appel d'outil, au démarrage ou à la fin d'une session, lorsqu'une erreur intervient…) ;
5. des skills ;
6. etc.

Ces fonctionnalités se répartissent en deux familles : celles qui agissent avant l'appel au LLM, et celles qui agissent après. [Birgitta Böckeler](https://martinfowler.com/articles/harness-engineering.html) (Thoughtworks) les appelle les *guides* (ils orientent l'agent avant qu'il agisse, via son contexte) et les *sensors* (ils observent ce qu'il a produit et l'aident à se corriger).

Concevoir son harnais, c'est configurer chacun de ces éléments pour l'adapter à son projet, dans le but de faire du code qui respecte les standards de qualité du produit, d'optimiser les coûts de tokens, et de supprimer petit à petit l'humain dans la boucle.

## Personne ne développe sans harnais

![C'est le harnais qui choisis son ingénieur](/images/human-harness.png)

En tant que développeurs, nous avons aussi eu recours à des harnais.

Notre contexte : ce qu'on a appris pour coder convenablement comme les règles métier, les livres pour mieux coder, les spécificités du langage, etc. Tout ce qui est dans notre cerveau pour développer.

Nos vérifications : ce qui se déclenche pendant ou après le code comme les erreurs de compilation ou de lint, les tests métier ou d'archi qui échouent, les checks de sécurité qui échouent, etc. Toutes les règles qu'on a mises en place pour sécuriser, homogénéiser et réduire les bugs.

Ces harnais nous ont permis de créer du code lisible et fonctionnel. Maintenant que les modèles codent plus rapidement que nous, il est temps qu'ils en héritent.

## Quel harnais de base choisir ?

Vous hésitez sûrement entre [OpenCode](https://opencode.ai/), [Claude Code](https://claude.com/product/claude-code), [Pi](https://pi.dev/), [DeepSeek Harness](https://www.deepseek.com/en/harness/), [Codex](https://openai.com/fr-FR/codex/), [Z Code](https://zcode.z.ai/en), ou même [Unharnessed](https://unharnessed.dev/fr).

Par chance, des personnes ont dépensé des milliards de tokens pour comparer ces harnais de base : FrontierHarness Eval v1.1 a lancé plus de 27 000 runs sur cinq modèles, en mesurant le prix par tâche et le pourcentage de tâches résolues. Selon les modèles, les harnais sont plus ou moins bons, mais en moyenne quatre sortent du lot sur le rapport coût/réussite : OpenCode, Pi, Codex et Z Code (classement consulté en décembre 2026).

Comme tout va très vite en IA, voici les liens des benchmarks, qui seront beaucoup plus à jour que mes écrits :
- [FrontierHarness Eval v1.1](https://frontierharness.org/leaderboard/v1.1/)
- [Harness Leaderboard](https://huggingface.co/spaces/harness-hub/harness-leaderboard)

Je pense qu'il vaut mieux commencer avec un harnais *clé en main* comme OpenCode, Claude Code ou Codex puis aller vers des solutions minimalistes comme Pi, histoire de bien comprendre tout ce qu'il est possible de faire avant d'entrer dans la personnalisation extrême. C'est comme débuter sur Ubuntu avant d'aller dans les limbes d'Arch Linux.

## Guider le LLM via l'AGENTS.md

`AGENTS.md` est la base du harnachage. Ce fichier se place à la racine de votre projet, là où vous lancez votre harnais.

À mon avis, la plus grosse erreur est de le faire remplir par l'IA, via la commande `/init`. La [doc de Claude Code](https://code.claude.com/docs/en/memory) la recommande comme point de départ, mais l'IA a besoin d'un `AGENTS.md` qui lui apprend des choses qu'elle ne sait pas déjà, donc qu'elle ne peut pas générer. Une étude de l'ETH Zurich ([Gloaguen et al., 2026](https://arxiv.org/abs/2602.11988)) va dans ce sens : les fichiers de contexte générés par un LLM n'améliorent pas le taux de réussite, font moins bien que ceux écrits par des développeurs, et augmentent le coût d'inférence de plus de 20 %. Si vous lancez quand même `/init`, supprimez ensuite tout ce que l'agent trouverait seul en lisant le code.

De plus, ces `AGENTS.md` n'ont de sens que pour porter les spécificités de vos projets ou habitudes de développements, qu'un LLM ne peut pas deviner. Par exemple les commandes à effectuer à chaque fin de développement, votre stratégie de test (qui ne se résume pas à "une méthode égal un test", sinon visionnez ce [talk](https://www.youtube.com/watch?v=ohV6GvCIeLY)) ou des règles d'architecture.

La seconde plus grosse erreur est de le surcharger en mettant toutes les règles possibles et en lui expliquant tout. Vous devez trouver le juste milieu entre ne pas dire assez et trop lui dire.

Partez d'un fichier presque vide : quelques lignes sur le contexte métier, puis ajoutez des règles au fur et à mesure.

Deux signaux indiquent qu'il faut ajouter une ligne :
1. l'agent n'a pas produit le code désiré ;
2. l'agent a utilisé trop d'outils pour trouver un résultat.

Votre `AGENTS.md` doit contenir :
1. du contexte métier : « Tu es sur une application de rencontre pour animaux, pour l'instant on ne gère que les iguanes mais on va gérer d'autres espèces, comme les lémuriens, les phacochères, les chevaux, les pieuvres… Chaque espèce sera dans un *bounded context* différent et le code devra être homogène entre eux. » ;
2. du contexte technique : « l'appli est en presque-clean archi : controller > usecase > port > adapter > repository ; les usecases accèdent aux objets du domaine. » ;
3. les spécificités du projet : « les tests unitaires se terminent par UTest, les tests d'intégration se terminent par ITest » ;
4. une arborescence simplifiée de votre codebase ;
5. un lien vers votre Makefile.

L'`AGENTS.md` doit rester concis, il est d'usage de le garder sous les 200 lignes. Je me contente d'une soixantaine de lignes, et quand il déborde, j'utilise le chargement progressif (*progressive disclosure*) : au lieu de tout écrire dans l'`AGENTS.md`, je n'y mets qu'un pointeur vers un autre fichier Markdown, que l'agent ne lit que si sa tâche le concerne. Par exemple : « si tu fais des tests, lis `./test/strategie_de_test.md` ». Ainsi, l'agent ne charge que le contexte nécessaire à sa tâche.

Attention à ne pas faire ce chargement progressif avec un @ (`@./test/strategie_de_test.md`) : le harnais importe alors directement le fichier dans le contexte, comme du templating, et vous perdez tout l'intérêt de ne le charger qu'au besoin.

Ce chargement progressif devrait vous faire penser à un autre concept : les skills. Ces skills sont juste des dossiers qui contiennent un fichier `SKILL.md`. Au démarrage, le harnais n'injecte dans le contexte que son nom et sa description, ce qui est entre tirets `---` dans l'exemple ci-dessous (on appelle ça le frontmatter). L'agent juge ensuite s'il a besoin de ce skill via la description, et dans le cas positif charge le reste du fichier.

`.claude/skills/nouvelle-espece/SKILL.md` :
```markdown
---
name: nouvelle-espece
description: Crée le bounded context d'une nouvelle espèce (lémurien, phacochère, pieuvre...). À utiliser dès qu'on ajoute une espèce à l'application.
---

1. copie la structure de `src/main/java/iguane/` dans `src/main/java/<espece>/` ;
2. renomme les classes mais garde les mêmes noms de méthodes que pour l'iguane ;
3. ajoute un test UTest par usecase ;
4. lance `make test` avant de rendre la main.

```

Vous pouvez aussi glisser des scripts dans le dossier du skill, que l'agent exécutera sans les lire, donc sans coûter de tokens.

Pour choisir : ce qui sert à toutes les tâches va dans l'`AGENTS.md`, ce qui ne sert qu'à un type de tâche va dans un skill. Les skills ne sont pas nécessairement spécifiques à un projet, ils peuvent aussi être pour toute votre entreprise (par exemple un skill générateur de slides qui respecte votre direction artistique) ou pour tout le monde (par exemple un skill qui vous aide à cadrer vos sujets, comme [grill-me de Matt Pocock](https://github.com/mattpocock/skills)).

### Votre code guide plus que vos règles

L'`AGENTS.md` n'est pas le seul guide de votre agent : le code qu'il lit en est un autre, souvent plus puissant. Un LLM prédit la suite la plus probable de ce qu'il a sous les yeux ; plus votre code est cohérent, plus cette suite est évidente, et plus le code produit lui ressemble. OpenAI en a fait le constat en développant avec Codex : « Codex reproduit les patterns qui existent déjà dans le dépôt, même inégaux ou sous-optimaux » ([Harness engineering](https://openai.com/index/harness-engineering/)). Ils parlent d'entropie : sans entretien, le désordre s'accumule. D'autres vont plus loin : l'agent suit les patterns du code qui l'entoure plus fidèlement que vos règles ([madewithlove](https://madewithlove.com/blog/your-codebase-is-part-of-the-prompt/)).

C'est la théorie de la [vitre brisée](https://fr.wikipedia.org/wiki/Hypoth%C3%A8se_de_la_vitre_bris%C3%A9e), popularisée par *The Pragmatic Programmer* : une vitre cassée qu'on ne répare pas invite à en casser d'autres.

En pratique, désignez un module de référence dans l'`AGENTS.md` : « pour toute nouvelle espèce, inspire-toi de `iguane/` ». Lorsque l'agent reproduit un mauvais pattern, retirez le mauvais exemple du code plutôt que d'ajouter une règle dans l'`AGENTS.md` : c'est aussi ça, la boucle erreur → garde-fou.

Même si l'`AGENTS.md`, les skills et le code existant guident l'agent, ils ne suffisent pas à l'empêcher de faire des bêtises. Ceux-ci sont probabilistes, le LLM n'est pas obligé de respecter ces guides. C'est comme interdire les bonbons à un enfant en laissant le bocal ouvert sur la table. Heureusement, il existe les hooks.

## Les hooks : la confiance n'exclut pas le contrôle

Votre LLM a terminé de coder mais lorsque vous vérifiez ce qu'il a fait, vous constatez qu'il n'a pas respecté vos standards d'architecture (que vous lui aviez pourtant donnés dans l'`AGENTS.md`), que certains tests sont cassés, et qu'en plus le code a des problèmes de lint.

Les hooks sont là pour corriger ce problème. Ceux-ci sont déterministes, ils vont forcément s'exécuter, comme les impôts chaque fin d'année. Vous connaissez sûrement les hooks de pré-commit, qui déclenchent du code lorsque vous faites un `git commit`, juste avant de commiter. Eh bien c'est pareil pour les hooks de harnais.

Selon les harnais de base, vous pouvez exécuter du code avant l'appel d'un outil, par exemple pour empêcher un malencontreux `rm -rf /`, ou après l'appel de l'outil d'écriture de code pour relancer le lint. Lorsqu'un hook échoue, l'erreur apparaît dans le chat du LLM, pour qu'il comprenne ce qu'il a mal fait et qu'il le corrige (comme pour les développeurs qui corrigent leurs pipelines rouges).

Lorsqu'un agent a terminé sa tâche, je lance deux types de hooks :
- ceux qui jugent la forme (lint, tests d'architecture),
- et ceux qui jugent le fond (tests de règles métier).

Pour ça, j'utilise un Stop hook : il se déclenche quand l'agent pense avoir terminé et s'apprête à vous rendre la main. C'est le bon moment pour lancer les vérifications plus longues, qu'on ne veut pas relancer après chaque écriture de fichier. Les exemples qui suivent sont pour Claude Code ; les autres harnais ont des équivalents.

Voici comment le déclarer dans votre `.claude/settings.json` :
```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          { "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/archi.sh",
            "timeout": 30 }
        ]
      }
    ]
  }
}

```

Comme pour vos pipelines, vous devez veiller à la rapidité de vos hooks. J'ai par exemple remplacé mes tests ArchUnit, qui mettaient vingt secondes à se lancer, par des scripts sh instantanés.

Voici mon script `.claude/hooks/archi.sh` :
```bash
#!/usr/bin/env bash
input=$(cat)
echo "$input" | grep -q '"stop_hook_active": *true' && exit 0
cd "$CLAUDE_PROJECT_DIR" || exit 0

status=0
check() {
  local couche=$1 interdit=$2 message=$3
  local violations
  violations=$(grep -rnE "^import .*\.($interdit)\." --include='*.java' src/main/java | grep "/$couche/")
  if [ -n "$violations" ]; then
    echo "$message" >&2
    echo "$violations" >&2
    status=2
  fi
}

check controller "port|adapter|repository" "Un controller n'appelle que des usecases. Déplace cette logique dans un usecase."
check usecase "adapter|repository" "Un usecase passe par un port. Crée un port et injecte-le à la place de l'adapter."
check domain "controller|usecase|port|adapter|repository" "Le domaine ne dépend de rien. Retire cet import."

exit $status


```

Lorsqu'un hook sort en `exit 2`, son message est injecté dans le contexte. Il est important que ces messages expliquent ce qui est cassé et comment le réparer, afin de guider votre agent.

Au début du script, la ligne `stop_hook_active` empêche l'agent de partir en boucle infinie s'il n'arrive pas à corriger l'erreur, ou en cas de bug dans votre script : ce champ vaut `true` quand l'agent a déjà été relancé par un Stop hook, et le script le laisse alors s'arrêter. Contrepartie : l'agent n'a qu'une seule tentative de correction. Si la violation persiste, c'est la CI (ou vous) qui la rattrapera.

### Vos agents sont des filous, protégez vos garde-fous

Pour faire passer vos vérifications, l'agent peut modifier ou supprimer le test qui échoue, ajouter un `@Disabled`, contourner votre grep avec un import qualifié, voire éditer directement `.claude/hooks/archi.sh`.

Protégez donc les garde-fous eux-mêmes :
- un hook PreToolUse qui bloque l'écriture dans `.claude/` et dans les tests existants (l'agent peut en ajouter, pas en retirer) ;
- une CI qui rejoue les mêmes vérifications et qui échoue si des tests ont été supprimés ou désactivés : c'est le filet final, celui que l'agent ne peut pas modifier.

### La boucle erreur → garde-fou en pratique

Reprenons l'appli d'iguanes, avec deux erreurs de l'agent : une qu'un script peut détecter, une autre *inscriptable*.

**Une erreur détectable : un repository importé dans un controller.**

1. Un `grep` suffit à la repérer : vous ajoutez tout de suite le `check controller` au script `archi.sh`, sans passer par l'`AGENTS.md`.
2. À la feature suivante, l'agent recommence. Le Stop hook casse, l'agent lit le message, déplace la logique dans un usecase et rend la main avec une archi propre.
3. Vous ne corrigez plus jamais cette erreur à la main.

**Une erreur indétectable : du code trop compliqué.**

1. Pour ajouter la « couleur des écailles », l'agent crée une interface, une factory et trois classes là où un champ suffisait. Aucun script ne sait juger qu'un code est trop compliqué.
2. Vous ajoutez une ligne dans l'`AGENTS.md` : « fais la solution la plus simple ; pas d'abstraction tant qu'il n'y a pas plus de 3 implémentations ».
3. L'agent n'est pas obligé de respecter cette règle, mais elle est dans son contexte à chaque tâche, et la plupart du temps il la suit. S'il récidive, cherchez dans le code l'exemple qu'il imite et supprimez-le (voir *Votre code guide plus que vos règles*).

Priorisez toujours l'ajout d'un hook (déterministe) à l'ajout d'une règle de contexte (probabiliste). De plus, votre agent sait lire et comprendre les fichiers de lint ou les scripts de vérification, et ainsi les utiliser en contexte sans que vous ne leur précisiez.

## Isolez l'agent pour éviter ses bêtises

Vous avez ajouté des hooks pour bloquer les commandes malveillantes, vous voilà rassurés. Mais votre agent peut toujours trouver de nouvelles commandes, ou écrire puis exécuter un fichier Python qui envoie vos données sur un serveur au Pérou. Vous ne pourrez jamais bloquer toutes les commandes néfastes sur vos systèmes.

![Tout autoriser dans un container pour limiter les risques](/images/autorisation.jpg)

Vous avez alors deux extrêmes : tout valider à la main, ce qui est sûr mais vous fait passer vos journées à appuyer sur Entrée (le rêve, hein !?), ou tout autoriser, ce qui est confortable mais vous expose au premier dérapage.

Bon, en vrai, on est beaucoup à tout autoriser sans avoir de problèmes. Mais on n'est jamais à l'abri d'une injection de prompt lorsque votre LLM navigue sur le Web, ou pire, qu'un serveur d'inférence malveillant renvoie directement des appels d'outils pour exfiltrer vos données.

La troisième voie, c'est d'isoler l'agent : tout lui autoriser, mais dans une boîte. J'enferme mon harnais et mon code dans une micro-VM avec [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) (`sbx`). Depuis le dossier du projet :

```console
$ cd ~/mon-projet
$ sbx policy init balanced
$ sbx run --name mon-projet claude
```

Remplacez `claude` par l'agent que vous utilisez. La politique réseau `balanced` autorise les services de développement courants et bloque les autres destinations tant que vous ne les avez pas approuvées. Le dossier courant est monté en lecture-écriture dans la sandbox : l'agent travaille sur votre code, mais n'a plus accès au reste de votre ordinateur ni à tout Internet. Bravo, vous venez de le *contrôle-parenter*.

Attention, la sandbox protège votre machine, pas ce qui est dedans : un token Git ou une clé d'API présents dans le projet restent exfiltrables vers les domaines autorisés.

J'ai parlé de Docker Sandboxes mais il existe d'autres outils comme les [devcontainers](https://containers.dev/) ou [Daytona](https://www.daytona.io/). Aussi, certains harnais proposent des sandboxes natives, comme Claude Code, Codex ou Zed.

## Et la revue humaine dans tout ça ?

Guidé par l'`AGENTS.md` et les skills, contrôlé par les hooks, isolé dans une sandbox : reste à savoir quand vous pouvez lui faire confiance sans relire.

Si vous suivez la boucle erreur → garde-fou, vous devriez arriver à un niveau de confiance assez élevé pour ne plus faire de revue vous-même, au moins sur les fonctionnalités non sensibles et non complexes. Ce qui nous ramène à un ancien concept craft : le [ship / show / ask](https://martinfowler.com/articles/ship-show-ask.html) de Rouan Wilsenach.

Classez chaque changement selon trois critères : sa sensibilité (paiement, sécurité, données personnelles), sa complexité, et la couverture de tests de la zone touchée.
- **Ship** (merge sans revue) : changement simple, dans une zone bien couverte par les tests et les hooks. Par exemple, ajouter un champ « couleur des écailles » au profil d'un iguane.
- **Show** (merge, puis revue après coup) : nouvelle fonctionnalité non sensible. Par exemple, le bounded context des lémuriens généré par le skill `nouvelle-espece` : il passe les hooks, vous le parcourez après le merge pour vérifier que le métier est juste.
- **Ask** (revue avant merge) : tout ce qui touche au paiement, à la sécurité, aux données personnelles, aux migrations de base, ou à une zone mal couverte. Par exemple, l'abonnement premium ou la messagerie entre propriétaires.

Pour savoir si vous pouvez déplacer le curseur vers « ship », mesurez votre confiance avec deux indicateurs :
- le nombre de bugs remontés après merge sur le code produit par l'agent ;
- la fréquence de vos interventions : combien de fois vous corrigez l'agent à la main, ou relancez une tâche.

Tant que ces deux chiffres baissent, vous pouvez faire passer de nouvelles catégories de changements de « ask » à « show », puis de « show » à « ship ».

## Conclusion : keep going

Commencez par deux gestes : une règle dans votre `AGENTS.md`, et un Stop hook qui casse quand l'agent sort de votre architecture. Le bon indicateur est le nombre de fois où vous corrigez l'agent à la main : tant qu'il baisse, vous êtes sur la bonne voie. Ensuite viendront les vrais sujets — coûts, latence des hooks, autres usecases à harnacher, et que faire quand un nouveau modèle sort et n'a plus besoin d'un harnais aussi efficace : c'est le thème du prochain article.