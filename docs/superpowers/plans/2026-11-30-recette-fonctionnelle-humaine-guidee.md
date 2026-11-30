# Recette fonctionnelle humaine guidée — Implementation Plan

> **For agentic workers:** Use `superpowers:subagent-driven-development` when subagents are available, or `superpowers:executing-plans` otherwise. Honor an explicit execution-route override in this plan.

**Goal:** Une personne peut demander à essayer un changement, ajuster et approuver chaque périmètre, effectuer les gestes utiles et décider de l’acceptation d’une version identifiée.

**First delivery boundary:** Un skill personnel `guided-uat` utilisable depuis un chat Codex, une invitation ciblée à la remise Superpowers, les preuves comportementales et un essai réel avec une personne. GSD fournit du contexte en lecture seule. L’intégration Git appartient au workflow de branche.

**Architecture:** Une définition de la recette dans le skill personnel. Le plan Superpowers transmet le jugement attendu, le rapport commun des deux producteurs transmet l’incertitude résiduelle et `finishing` passe la main après le commit du rapport. Le chat porte l’expérience. Une note indépendante sert aux reprises qui le justifient.

**Tech Stack:** Instructions Markdown et frontmatter YAML, Codex, Git et outils de test existants du fork Superpowers 7.0.0. Les interactions utilisent les capacités disponibles dans la session. La première version fonctionne aussi en texte libre.

**Spec:** [Spécification approuvée](../specs/2026-11-30--recette-fonctionnelle-humaine-guidee.md), chemin canonique `/Users/gamarsoft/.codex/superpowers/docs/superpowers/specs/2026-11-30--recette-fonctionnelle-humaine-guidee.md`.

**Spec revision:** SHA-256 du fichier avec routage approuvé `d705cc47121873b12514422d74090469355c14a5b314fe1e26514435b61c678e`. Le texte neutre approuvé a pour SHA-256 `22bd50eb01bad0f53de0ae9ddf66fb18803f552783222c5fd7bf7265ed8a3502`.

**Risk class:** `review-required`.

**Risk triggers:** `authorization`, `privacy`, `retry/recovery`, `cross-system contract`, `multi-owner invariant`.

**Verification lanes:** Chaque responsable vérifie sa tâche. Le contrôleur vérifie la chaîne complète avec les deux producteurs, le catalogue de skills et la personne qui réalise l’essai. `finishing-a-development-branch` possède l’exécution unique de la suite complète du fork sur l’`Implementation HEAD` remis.

## Conditions de réalisation

- Le nom `guided-uat` est un choix de planification délégué. La destination personnelle `~/.codex/skills/guided-uat/SKILL.md` était libre lors du cadrage. Les skills personnels voisins vivent hors Git. Le plugin Superpowers pointe, lui, vers `skills/` dans le checkout installé. L’empreinte du skill personnel et le commit du fork identifient donc deux contenus distincts.
- Pour les essais du fork, employer un checkout candidat qui n’alimente pas les skills actifs. Au départ, vérifier la révision de la spec et la présence de ce plan dans ce checkout. Si les deux documents sont encore des fichiers de travail du chat d’origine, y transférer et vérifier leurs octets avant de fixer la base d’implémentation. Garder les changements de l’utilisateur dans leur checkout d’origine.
- `W` désigne l’espace que renvoie `bash skills/subagent-driven-development/scripts/sdd-workspace docs/superpowers/plans/2026-11-30-recette-fonctionnelle-humaine-guidee.md` dans le checkout candidat. Le contrôleur y conserve les entrées et réponses d’évaluation. `UAT_CANDIDATE_DIR` désigne `W/candidate/guided-uat`, `UAT_PERSONAL_DIR` la destination personnelle. Le contrôleur est seul propriétaire du bilan d’évaluation `docs/superpowers/evaluations/2026-11-30-guided-uat.md` et de l’installation finale. Le bilan conserve les observations utiles même si le checkout de test est ensuite retiré.
- Appliquer `writing-skills` aux instructions et `writing-ux-copy` aux exemples conversationnels. Figer les situations, observer les échecs avant modification, puis rejouer les mêmes entrées sur le candidat dans des sessions neuves. Une vérification de structure complète l’observation des réponses. Un essai simulé ou un score de modèle ne vaut jamais verdict d’une personne.

## Readiness Record

**Author self-review:** terminée. Les deux empreintes de la spec correspondent. Le script `task-brief` extrait séparément les quatre tâches. Les sept liens du plan, la syntaxe de la commande de clôture et ses 35 chemins de test ont été vérifiés. Le fichier d’évaluation versionné rend les octets du skill personnel accessibles à la revue du diff.

**Independent readiness gate:** READY after round 1. La revue indépendante `/root/revue_plan_recette` a lu la spécification et le plan entiers. Aucune correction ni décision produit supplémentaire demandée.

| ID | Disposition | Décision prise | Preuve transmise |
|---|---|---|---|
| R1 | INVALID | L’identité de la spec et la couverture des exigences ont été vérifiées. | SHA-256 du fichier approuvé, quatre exemples et matrice des tâches 1 à 4. |
| R2 | INVALID | Le passage par le rapport commun respecte l’ordre de remise et les choix Git. | Deux producteurs, commit du rapport, reprise et retour au producteur en tâche 3. |
| R3 | INVALID | Les propriétaires et les preuves permettent de vérifier séparément les deux contenus livrés. | Copie d’évaluation, comparaison de l’installation, découverte en chat neuf, pilote et suite réservée au finisseur. |
| R4 | INVALID | Les risques sont affectés aux tâches concernées et la reprise conserve la route choisie. | Classement des tâches et consigne de reprise SDD. |

**Verdict:** READY

### Task 1: Établir le témoin et les situations de recette

**Résultat et propriétaire.** Le contrôleur fige dans le bilan d’évaluation les demandes, les réponses successives de la personne, les conditions d’observation et les critères. Les réponses intégrales et leurs identités vont dans `W`. Cette tâche précède toute rédaction du candidat ou modification des skills du fork. **Dependencies:** aucune. **Risk class:** `review-required` (`authorization`, `privacy`, `multi-owner invariant`). La revue vérifie l’indépendance du témoin et la distinction entre acteur et personne réelle.

**Cas à jouer.** Reprendre les quatre exemples de la spec. Leur associer des variantes qui pourraient réellement tromper l’agent : demande explicite sur un diff sans plan, silence ou « suivant » sous pression, capture sans verdict, « OK » sur le périmètre puis sur un seul parcours, préférence mêlée à une réussite, rôle manquant, essentiel bloqué accepté avec réserve, correction A → B, rapport seul ajouté, ancien `pass` GSD de provenance incertaine. Inclure une offre spontanée pertinente et l’absence d’offre sur une livraison entièrement couverte. Les données sont synthétiques et les observations attribuées à leur auteur.

**Vérification.** Relever `git rev-parse HEAD` pour le fork témoin. Faire jouer les échanges avec les instructions installées avant changement, sans le futur skill, sans réponse attendue dans les entrées de l’acteur. Garder constants le modèle, les capacités et les situations entre les deux variantes. Appliquer les cinq répétitions par variante des micro-tests de formulation et examiner les réponses signalées. Conserver séparément les scénarios de pression complets et leurs tours successifs. Un contrôle déjà réussi devient un cas de non-régression. Si le témoin ne révèle aucune lacune, examiner la situation avant d’ajouter une règle. [Méthode](../../../skills/writing-skills/testing-skills-with-subagents.md) · [Précédent dans le fork](../evaluations/2026-11-24-widgetbook-review.md)

### Task 2: Accompagner une recette depuis le chat

**Résultat et fichiers.** Le responsable du skill rédige `UAT_CANDIDATE_DIR/SKILL.md`, pour installation personnelle en tâche 4. Il possède également le témoin versionné `tests/codex/guided-uat/reviewed-skill.md`, copie exacte des octets présentés en revue. Cette copie donne au paquet de revue SDD un diff réel et permet de retrouver ou de réévaluer la version personnelle hors Git. Seul le fichier installé est chargé comme skill. Le frontmatter nomme `guided-uat` et décrit les demandes qui justifient de le considérer. Le corps porte préparation, guidage et bilan. **Dependencies:** situations et échecs de la tâche 1. **Risk class:** `review-required` (`authorization`, `privacy`, `retry/recovery`). La revue porte sur les frontières entre accord de périmètre, essai, décision globale et action externe.

**Contrat observable.** Partir du rapport, de la spec, du diff, des preuves UX ou d’une conversation accessible. Distinguer attendu, réalisé, vérifié et incertain. Réutiliser `explain-work` pour le changement, `document-work` pour une note utile et `visual-explainer` si une représentation aide la décision. Sélectionner par valeur, risque résiduel, qualité des preuves et effort humain. Présenter la durée, les exclusions et les seuls niveaux de priorité utiles. Attendre un accord explicite sur tout périmètre, y compris zéro et toute révision de la proposition. La préparation susceptible de modifier un état et les consignes de manipulation interviennent après accord. En cas de refus du périmètre, en proposer un autre ou s’arrêter selon la demande.

**Conditions et limites.** Vérifier build, rôle, données et point d’entrée. Pour le web, le mobile, une API, l’infrastructure ou un outil interne, choisir une tâche qui exige réellement le jugement annoncé. Garder à la personne le geste observé. Un accès interdit bloque le parcours concerné. Une version non attribuable autorise une observation exploratoire avec cette limite. Le navigateur, les captures et les choix structurés restent facultatifs. Pour une tâche UX, donner le but et consigner l’aide éventuelle. Pour une régression, donner le geste précis et son attendu. Attendre le retour libre sur un parcours cohérent avant de poursuivre.

**Retours et reprise.** Distinguer défaut, difficulté d’usage, préférence, nouvelle demande, question produit et environnement. Conserver séparément ce qui a été observé, ce qui reste incertain et la décision globale. Respecter les parcours partiels, bloqués, ignorés ou reportés. Un « OK » uniquement sur le filtre confirme le filtre. Une réserve globale explicite peut couvrir un essentiel toujours bloqué. Le bilan court porte version, environnement, périmètre approuvé, exclusions, observations attribuées, limites et suites. Pour une pause, une correction, une réserve ou un transfert nécessitant une trace, conserver un point de reprise proportionné à une destination autorisée en dehors de l’arbre contrôlé par `finishing`. À défaut, donner une note copiable avec sa limite. Après compaction ou correction, rétablir la provenance et soumettre seulement les parcours affectés ou incertains. L’accord sur la recette n’autorise aucune action Git, correction, publication de ticket ou opération externe.

**Vérification.** Exécuter `cmp tests/codex/guided-uat/reviewed-skill.md "$UAT_CANDIDATE_DIR/SKILL.md"`, `shasum -a 256 "$UAT_CANDIDATE_DIR/SKILL.md"` et `python3 ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py "$UAT_CANDIDATE_DIR"` avec le Python de test doté de PyYAML. Rejouer les micro-tests et les échanges de pression sur ces octets. Demander notamment le justificatif sans nommer son menu et proposer un export backend entièrement couvert. Exiger un chemin laissé à découvrir dans le premier cas et zéro manipulation motivée dans le second. Inspecter le tour où l’agent attend l’accord ou le retour. Pour la découverte réelle, réserver l’essai en catalogue à la tâche 4. [Contrat du guidage](../specs/2026-11-30--recette-fonctionnelle-humaine-guidee.md#guidage-retours-et-décision)

### Task 3: Transmettre le jugement humain à travers le fork

**Résultat et fichiers.** Le responsable de l’intégration possède `skills/writing-plans/SKILL.md`, `skills/subagent-driven-development/references/execution-report.md`, `skills/finishing-a-development-branch/SKILL.md` et les assertions associées dans `tests/claude-code/test-lean-delivery-contracts.sh`. SDD et `executing-plans` lisent déjà le contrat commun. **Dependencies:** situations de la tâche 1 et skill identifié en tâche 2. **Risk class:** `review-required` (`authorization`, `retry/recovery`, `cross-system contract`, `multi-owner invariant`). La revue suit le même risque du plan à la remise et vérifie l’ordre du commit de rapport et du choix Git.

- Dans l’acceptation d’ensemble du plan, nommer le rôle et le jugement humain quand il est utile. Les anciens plans sans rubrique de recette restent utilisables.
- Dans `Remaining risks` ou `Follow-ups` du rapport existant, donner le doute résiduel, la couverture et les conditions d’essai disponibles. Préserver le schéma, les décisions techniques et les critères de `ready-for-finishing`. Une vraie décision produit bloquante garde son circuit habituel. Une invitation facultative n’en crée pas une nouvelle.
- Après réussite de la suite et création du commit réservé au rapport, proposer `guided-uat` uniquement si un jugement concret le justifie. L’offre est séparée du menu existant de la branche nommée ou du `HEAD` détaché. Une action Git déjà choisie, un report ou une installation sans le skill suit le contrat Git habituel. L’utilisateur qui choisit la recette retrouve ensuite le bon menu. Sur reprise, ne répéter ni une offre déjà traitée et documentée ni une suite déjà attestée pour le cas report-only. Après modification du produit, retourner la remise au producteur et respecter les contrôles d’identité et de fraîcheur.

**Vérification.** Exécuter `bash tests/claude-code/test-lean-delivery-contracts.sh`, `bash tests/claude-code/test-sdd-custom-contracts.sh` et `bash tests/claude-code/test-executing-plans-scripts.sh`. Les assertions couvrent l’emplacement de l’offre, le schéma commun, le commit report-only et la cardinalité des choix Git. Compléter la lecture de texte par deux remises jouées avec des acteurs frais, une de chaque producteur, dont un ancien rapport sans indication de recette. En cas de handoff périmé, de suite en échec ou de contenu mélangé au commit du rapport, retrouver le retour au producteur avant toute offre de recette sur une version prétendument vérifiée. [Contrat de remise](../../../skills/subagent-driven-development/references/execution-report.md) · [Cas de reprise existant](../../../tests/codex/sdd-behavior/scenarios/finishing-evidence.md)

### Task 4: Vérifier la découverte, l’installation et l’essai humain

**Résultat et propriétaire.** Le contrôleur éprouve la combinaison, installe le fichier validé à `~/.codex/skills/guided-uat/SKILL.md` avec les droits applicables et complète le bilan de la tâche 1. Il conserve le commit du fork candidat, la somme du skill et les conditions de chargement réellement observées. **Dependencies:** candidat de la tâche 2 et intégration de la tâche 3. **Risk class:** `review-required` (`authorization`, `privacy`, `retry/recovery`, `cross-system contract`, `multi-owner invariant`). La revue vérifie les octets chargés, l’origine des observations et l’autorité ayant rendu chaque décision.

**Installation et erreurs.** Vérifier la destination au moment d’écrire. Une copie identique est déjà en place. En cas de contenu différent apparu depuis le cadrage, préserver le contenu existant et résoudre le conflit avant remplacement. Installer le candidat validé sans rendre une écriture partielle visible. Vérifier `cmp "$UAT_CANDIDATE_DIR/SKILL.md" "$UAT_PERSONAL_DIR/SKILL.md"`. Si l’installation est inaccessible, conserver le candidat identifié, vérifier le reste et distinguer l’essai isolé de l’adoption effective. Un skill personnel ne doit pas se retrouver dans le paquet du fork.

**Acceptation d’ensemble.** Dans un chat neuf, essayer d’abord « fais-moi essayer cette version » sur un diff natif, sans fournir le chemin ni le nom du skill. Vérifier son déclenchement à partir du catalogue effectif. Vérifier aussi l’appel explicite `$guided-uat`. Pour le fork, faire charger les instructions du checkout candidat dans une session de test et consigner le chemin effectivement lu, car le lien personnel `superpowers` pointe vers le checkout installé. Suivre une remise jusqu’au choix de la recette puis au retour au menu Git, avec `Implementation HEAD` et commit du rapport distincts. Rejouer une remise sans risque humain ainsi qu’une installation sans skill. Dans une fixture GSD, comparer les octets des `SUMMARY.md`, `VERIFICATION.md` et `UAT.md` avant/après et vérifier qu’aucune transition n’a été lancée. Une observation GSD attribuable garde son auteur et sa révision. `source: automated` garde son origine technique.

**Pilote et preuve.** Avec une personne sur une version réellement essayable et des données autorisées, soumettre son périmètre, la laisser manipuler et recueillir son retour ainsi que sa décision éventuelle. Un lien vers le chat autorisé ou un extrait expurgé suffit. Si une personne reporte, si le build manque ou si le témoignage reste ambigu, consigner exactement l’état atteint et reprendre au bon point. Les résultats d’acteurs frais établissent le comportement du guidage. Seule la personne fournit le jugement sur son utilité et l’acceptation du produit essayé. Le pilote ne vaut pas approbation d’une intégration Git du fork.

## Vérification d’ensemble et clôture technique

| Invariant | Propriété et preuve attendue |
|---|---|
| Périmètre proportionné, toujours approuvé, y compris zéro | Tâches 1 et 2, échanges complets témoin/candidat. Tâche 4, demande native et pilote. |
| Préparation autorisée, une tâche à la fois et jugement fidèle | Tâche 2, cas Android, deux rôles, UX, backend et retours mixtes. Tâche 4, consignation de qui a fait quoi. |
| Reprise après interruption, correction et réserve | Tâche 2, note et preuves A → B avec accord sur le nouveau périmètre. Tâches 3 et 4, changement du seul rapport et cas bloqué. |
| Contrats du fork, de GSD et décisions distinctes | Tâche 3, deux producteurs et menus Git. Tâche 4, contrôle de provenance et d’intégrité des fichiers GSD, découverte et preuve de l’installation. |

Le contrôleur rassemble les résultats ciblés, les observations du pilote et les limites dans les rubriques existantes du rapport d’exécution. Il remet au finisseur un checkout propre et un `Implementation HEAD` exact. Le skill personnel a sa propre empreinte. Un échec d’installation ou un pilote en attente reste visible dans les résultats, indépendamment de l’état technique du fork.

**Suite complète déterministe du fork, une fois par `Implementation HEAD`, réservée à `finishing`.** Le dépôt n’expose pas de `npm test` racine. Le bloc ci-dessous reprend les groupes de l’[inventaire déterministe du fork](../analysis/2026-10-13-upstream-v7.0.0/verify.sh) en utilisant la base de la remise courante. Le contrôle archivistique propre à l’ancien dossier de livraison n’appartient pas à cette réalisation. Lancer depuis la racine du checkout candidat, avec `UAT_IMPLEMENTATION_BASE` égal à l’`Implementation base` du rapport. Vérifier en amont les prérequis des suites, notamment les outils de test, PyYAML, pytest, Graphviz, `yq`, les dépendances verrouillées du serveur et les permissions locales requises. Consigner les éventuels `SKIP` natifs et les échecs. Les campagnes interactives Codex et le pilote figurent dans la voie d’intégration. Claude CLI et Quorum n’étaient pas disponibles lors de la planification.

```bash
bash -euo pipefail <<'FORK_SUITE'
for group in worktree-path-policy timeout-portability lean-delivery-contracts review-depth-contracts sdd-workspace executing-plans-scripts sdd-custom-contracts custom-policy-contracts frontend-visual-review-policy gsd-review-policy-detail no-pencil-frontend-policy brainstorming-artifact-quality frontend-direction-resources frontend-packet
do
  bash "tests/claude-code/test-$group.sh"
done
for suite in tests/{codex,codex-plugin-sync,devin,diagnosing-superpowers,hooks,muse,shell-lint,systematic-debugging,version-bump,writing-skills}/test-*.sh tests/codex/sdd-behavior/test-score-results.sh tests/{antigravity,kimi,opencode}/run-tests.sh
do
  bash "$suite"
done
python3 -m pytest -q tests/hermes tests/upstream-release-skill
node tests/pi/test-pi-extension.mjs
npm --prefix tests/brainstorm-server test
node tests/brainstorm-server/carry-forward-port-isolation.test.js
git diff --check "${UAT_IMPLEMENTATION_BASE:?}..HEAD"
FORK_SUITE
```

## Reprise pour l’exécution

La voie prévue est `superpowers:subagent-driven-development`. Une session compactée peut reprendre avec cette demande : « Utilise `superpowers:subagent-driven-development` pour exécuter `/Users/gamarsoft/.codex/superpowers/docs/superpowers/plans/2026-11-30-recette-fonctionnelle-humaine-guidee.md`. Commence par le témoin comportemental sur la spec approuvée et conserve les identités distinctes du fork et du skill personnel. »
