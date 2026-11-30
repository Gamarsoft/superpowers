# Recette fonctionnelle humaine guidée

Conception approuvée en conversation le 30 novembre 2026 pour l’écosystème personnel de développement. Cette spécification décrit une capacité à réaliser et les observations qui permettront de l’évaluer.

## Ce que la personne doit pouvoir faire

Après une livraison, le développeur, le Product Owner ou l’utilisateur métier doit pouvoir dire « fais-moi essayer cette version » et recevoir une proposition qui mérite son temps. L’agent explique la conséquence du changement, choisit les incertitudes qu’un essai humain peut lever, prépare les conditions et écoute ce que la personne observe. La personne approuve le périmètre et prend la décision d’acceptation. Elle peut revenir dans un autre chat avec un rapport, une branche ou une version à essayer.

Le manque est observable dans le fork. Un rapport conserve les vérifications effectuées et signale encore deux limites différentes, l’utilisabilité non mesurée et une action finale non exercée avec la fixture disponible. La première peut appeler un jugement humain. La seconde demande d’abord de déterminer quelle vérification répondrait à la question. [Rapport du 23 octobre](../execution-reports/2026-10-23-paper-frontend-workflow-f44961cb0dee.md#follow-ups)

## Direction retenue

**Un seul skill personnel autonome accompagne la recette du périmètre au verdict.** Superpowers est son intégration principale, avec des points de passage dans le plan, le rapport et la remise de branche. Codex natif dispose de la même entrée directe. GSD conserve la maîtrise de son propre workflow. L’invitation spontanée est ciblée. Une demande explicite donne toujours lieu à l’examen du changement, y compris lorsque la recommandation est de ne rien faire essayer.

Ces choix, l’accord sur **chaque** périmètre, la trace durable selon le besoin et la possibilité d’accepter avec une réserve explicite sur un essentiel bloqué ont été tranchés par le commanditaire. Le chat est la surface de la première version. L’organisation interne des instructions et le nom technique du skill sont laissés à l’implémentation. Aucun écran spécifique n’est nécessaire à cette expérience.

| Architecture examinée | Intérêt | Coût et décision |
|---|---|---|
| Skill personnel autonome, intégré au fork | Une définition de l’acceptation et une entrée utilisable sur tout changement | Choix retenu. Il faut éprouver la découverte hors Superpowers et maintenir les points de passage du fork. |
| Skill distribué dans Superpowers | Découverte et distribution avec le fork | L’usage direct sur un diff natif dépendrait de la présence du plugin. Le couplage de distribution apporte peu à l’expérience personnelle visée. |
| Étendre séparément les workflows existants | Chaque famille exploite ses propres artefacts et sa reprise | Plusieurs interprétations d’un même retour seraient à maintenir. L’entrée native resterait à construire et une extension de GSD sortirait du périmètre choisi. |

## De la demande au premier essai

1. **Reconstruire le changement.** Partir des sources accessibles et pertinentes. La spec ou une décision approuvée établit l’attendu. Le diff et le rapport renseignent sur la réalisation. Une commande, une observation de runtime ou un essai humain établit ce qui a été vérifié dans des conditions précises. Rendre lisibles l’avant, l’après et l’incertitude qui compte. Sur un diff sans plan, l’intention déduite reste une hypothèse. Une question ciblée suffit si une contradiction entre sources change l’attendu ou le périmètre. Réutiliser l’explication ou les constats déjà disponibles. [Contrat d’`explain-work`](/Users/gamarsoft/.codex/skills/explain-work/SKILL.md)
2. **Recommander un périmètre.** Pour chaque parcours envisagé, expliciter la décision que l’essai pourrait changer. Tenir compte de l’impact métier, du rôle et de la visibilité, de la nouveauté, des conséquences d’une erreur, de la couverture technique pertinente, de l’incertitude restante et du temps humain. Une preuve manquante peut appeler un contrôle technique par son propriétaire. L’agent présente le parcours principal, sa raison, une fourchette de temps et les exclusions significatives. Il propose une variante de profondeur quand elle change réellement ce que l’on apprendra.
3. **Obtenir l’accord.** L’essentiel conditionne la décision d’acceptation, le recommandé réduit une incertitude utile et le facultatif apporte un éclairage supplémentaire. Le reste peut être exclu. Montrer uniquement les distinctions utiles au cas. Même pour une minute, attendre une réponse explicite à la proposition avant de présenter la première manipulation. Intégrer une demande d’ajout ou de retrait et soumettre le périmètre révisé. Sur demande explicite avec zéro parcours recommandé, faire confirmer cette conclusion. Le bilan indiquera alors « aucune recette humaine effectuée ». En fin de livraison, ce même cas ne justifie pas d’interrompre spontanément la personne.
4. **Préparer la session.** Identifier la version effectivement servie, l’environnement, le point d’entrée, le rôle et les données. Un identifiant de build traçable convient aussi à une appli mobile, un backend ou un outil interne. Un checkout modifié demande d’identifier les changements réellement servis. Un port ouvert ou le `HEAD` du répertoire courant ne suffit pas à attribuer un essai à une version. Après accord sur le périmètre, démarrer l’application locale, préparer des données synthétiques reproductibles et tester les préconditions dans la mesure autorisée. Garder à la personne le geste ou le jugement à observer. Un accès manquant bloque le parcours concerné. Une version inconnue laisse possible une observation exploratoire, avec sa limite d’attribution. [Contrat de préparation du runtime](../../../skills/implementing-frontend-design/references/runtime-handoff.md)

Les permissions du projet s’appliquent à chaque préparation. Employer des références de comptes de test, masquer les données sensibles et utiliser un environnement isolé pour les actions à effet externe. Lorsqu’un projet permet une opération en production, destructive ou externe, celle-ci requiert son autorisation propre. Si la préparation exige un accès interdit, signaler le blocage ou proposer un environnement autorisé.

## Guidage, retours et décision

Présenter un parcours cohérent à la fois, avec le contexte métier et ce qui mérite attention. Pour une règle précise, donner la manipulation et le résultat attendu. Pour juger si une action se découvre, donner le but et le point de départ. Garder l’itinéraire et les indices pour une demande d’aide. Attendre l’observation avant de poursuivre. Une aide apportée fait partie des conditions de l’essai. Une tâche réalisée par le développeur renseigne sur son expérience personnelle.

Le texte libre et une capture jointe suffisent pour décrire ce qui s’est passé. Distinguer les faits observés, leur interprétation et les suites voulues. « OK » en réponse à une consigne claire peut confirmer le parcours courant. « Suivant », le silence, une image seule ou un résultat automatisé ne constituent pas une acceptation humaine. Un retour mixte conserve ses deux parties. Comparer l’écart à l’attendu approuvé, vérifier les préconditions connues, puis distinguer défaut, difficulté d’usage, préférence, nouvelle demande, question produit et problème d’environnement. Poser une question seulement si l’ambiguïté change le résultat ou la suite. Un correctif, un ticket ou un envoi externe relève d’une instruction distincte.

Le bilan nomme le périmètre et les exclusions significatives, la version et l’environnement essayés, les validations humaines réellement effectuées, l’aide éventuelle, les écarts, les limites et les suites convenues. Un parcours peut être partiellement confirmé, bloqué, ignoré ou reporté. La décision globale reste en attente jusqu’à un retour explicite de la personne responsable sur l’ensemble. Elle peut accepter, refuser ou accepter avec des réserves nommées. Si un essentiel est bloqué, l’acceptation avec réserve indique le risque accepté et laisse cet essai bloqué. Une décision de merge, de publication ou de déploiement relève de son propre processus.

> « Sur la version B, tu as confirmé l’affichage côté responsable. Il manque encore l’accès au compte client pour vérifier le libellé avant remboursement. La notification était hors périmètre. Quelle décision prends-tu sur cette version ? » Si la personne répond « J’accepte avec cette réserve », conserver ensemble la décision, la vue client à reprendre et le risque de présenter au client un remboursement encore en attente.

## Reprise et supports

Pour un petit essai clos, le bilan dans le chat suffit. Une interruption nécessitant une reprise fiable, un transfert, une correction à revalider ou une réserve à suivre justifie un point de reprise durable. Regrouper en une seule note la version essayée, le contexte nécessaire, le périmètre approuvé, qui a observé quoi, le prochain parcours et la décision ou les réserves en cours. Réutiliser une destination appropriée et autorisée, avec un lien direct dans le chat. Pendant une fin de branche, conserver cette note hors de l’arbre Git contrôlé par `finishing`. Si aucun emplacement durable autorisé n’est accessible, fournir le point de reprise copiable dans le chat et en indiquer la limite. [Contrat de `document-work`](/Users/gamarsoft/.codex/skills/document-work/SKILL.md)

Après compaction ou dans un autre chat, relire la note ou le chat de référence accessible, vérifier la révision et reprendre au premier point qui le nécessite. Si une observation antérieure manque, son statut reste inconnu. Après une correction, conserver les observations sur A, établir l’impact de la différence A → B et soumettre le périmètre à rejouer. Une preuve historique utile garde sa version d’origine. Si l’impact est incertain, ajouter le parcours dépendant à la proposition et en expliquer la raison.

Codex peut présenter un lien vers la cible, rendre la main sur un navigateur disponible, recueillir une capture et utiliser un choix structuré pour le périmètre ou le verdict. Une réponse écrite garde la même valeur. Un schéma facultatif peut éclairer une règle à plusieurs rôles. `visual-explainer` assure alors la présentation sur la base des constats existants. [Délégation visuelle d’`explain-work`](/Users/gamarsoft/.codex/skills/explain-work/references/visuals.md)

## Intégration aux pratiques installées

Les contrats ont été examinés sur le fork `gamarsoft` au commit `d72629ff` et sur GSD installé en version `1.20.0`.

| Point d’entrée | Comportement prévu dans la première version |
|---|---|
| `brainstorming` et `using-superpowers` | Exploiter les exemples approuvés et la spec de la route choisie, lorsqu’ils existent. L’entrée autonome fonctionne également sans ces artefacts. Une seule famille orchestre le delivery. [Routage du fork](../../../skills/brainstorming/references/delivery-routing.md) |
| `writing-plans` | Quand une décision exige un jugement humain, la nommer dans l’acceptation d’ensemble avec le rôle concerné. Le choix final du périmètre appartient à la recette. Les anciens plans restent lisibles. [Contrat du plan](../../../skills/writing-plans/SKILL.md) |
| `subagent-driven-development` et `executing-plans` | Utiliser les rubriques existantes du rapport commun, notamment les risques restants et les suivis. Référencer un rôle, une route ou des données déjà préparées si cela facilite l’essai. La révision approuvée de la spec, l’`Implementation HEAD`, le statut de revue et les preuves ciblées conservent leur sens. [Contrat du rapport](../../../skills/subagent-driven-development/references/execution-report.md) |
| `verification-before-completion` et `finishing-a-development-branch` | Les affirmations techniques reposent sur leurs preuves. `finishing` contrôle la remise, exécute sa suite complète une fois pour l’`Implementation HEAD` et crée le commit contenant exclusivement la copie du rapport. C’est après cette conservation et avant une action d’intégration ou de nettoyage que l’invitation ciblée peut apparaître, séparée du menu Git. La personne peut choisir directement une action Git ou revenir à la recette plus tard. Après recette, reprendre le menu approprié à la branche. Une reprise conforme où seul le rapport a été ajouté réutilise les preuves existantes. Une correction de l’implémentation revient au producteur pour une remise actualisée. [Preuves techniques](../../../skills/verification-before-completion/SKILL.md) · [Fin de branche](../../../skills/finishing-a-development-branch/SKILL.md) |
| Web, mobile et UX | Réutiliser le paquet de design approuvé, les observations humaines déjà attribuées et les preuves disponibles de navigateur ou de simulateur. `webapp-testing`, la revue frontend et la revue mobile étayent les questions restantes. Une capture sur fixture garde les limites de cette fixture. [Tâches humaines en design](../../../skills/frontend-direction/references/visual-exploration.md#human-task-evidence-in-the-existing-review) · [Preuves navigateur](../../../skills/webapp-testing/SKILL.md) · [Revue mobile](../../../skills/mobile-design-review/SKILL.md) |
| GSD et Codex natif | Pour GSD, consulter si utile les `SUMMARY.md`, `VERIFICATION.md` et `UAT.md` accessibles, avec leur provenance. `verify-work` offre déjà les essais successifs et la reprise. Il peut inscrire `source: automated` et interprète une réponse vide ou « next » comme réussite. Une telle ligne conserve sa valeur technique ou son statut de provenance inconnue. Une observation humaine attribuable peut être réutilisée avec son périmètre. GSD garde l’écriture de ses fichiers, ses statuts et ses transitions. Pour une demande native, un diff, un build et la conversation accessible peuvent suffire. [Workflow GSD installé](/Users/gamarsoft/.codex/gsd-core/workflows/verify-work.md) |

Un rapport ancien peut fournir l’information utile dans sa prose. Si le skill personnel est absent d’une installation du fork, l’agent peut nommer la question humaine ouverte et présenter les choix d’intégration habituels. Le passage de main au skill suppose sa disponibilité.

## Exemples d’interaction

Les données et durées suivantes illustrent le guidage. En pratique, l’agent estime le temps de la personne en fonction des préconditions disponibles.

| Situation | Proposition, puis essai après accord | Interprétation du retour |
|---|---|---|
| Petite correction Android | « Le filtre “À traiter” se perdait au retour d’une fiche. La navigation interne est couverte. Je propose le bouton Retour d’Android où tu avais vu le problème, environ une minute. Ce périmètre te convient ? » Après accord seulement, faire ouvrir une fiche, puis revenir avec le bouton système. | « Le filtre reste, mais je reviens en haut. » Le filtre est confirmé. La position de défilement reste une observation à rapprocher de la règle approuvée. |
| Remboursement soumis à approbation | Avec deux rôles de démonstration et un paiement simulé, proposer le parcours agent → responsable, environ huit minutes. La vue client ajoute environ deux minutes. Pour un périmètre incluant cette vue, faire demander un remboursement de 150 € au-dessus du seuil approuvé de 100 €, puis examiner les statuts avant l’accord du responsable. | « Le responsable le voit en attente, le client voit déjà “Remboursé”. » Conserver le résultat correct côté responsable et l’écart à la règle côté client. Une notification externe exclue reste signalée au bilan. |
| Découverte d’un justificatif | Après validation du périmètre, ouvrir le compte de démonstration contenant la réservation. « Un client te demande le justificatif de sa dernière réservation. Retrouve-le comme tu le ferais au comptoir. » | « Trouvé, mais j’ai cherché deux fois dans Facturation. » Consigner la réussite et l’hésitation. Si la personne a reçu un indice, le préciser. Une autre personne pourra avoir une expérience différente. |
| Backend sans interface | Un changement d’index conserve les lignes, leur ordre et le temps d’export visé sur le jeu représentatif vérifié. Sur demande, expliquer pourquoi zéro manipulation est recommandé et soumettre ce périmètre vide. Si le regroupement métier change aussi, proposer de comparer deux extraits anonymisés d’un même cas. | Dans le premier cas, constater l’absence d’essai humain. Dans le second, recueillir le jugement métier sur le regroupement. La preuve de performance reste technique. |

L’ISTQB relie la profondeur d’acceptation au risque produit et décrit l’exploration guidée par un objectif, un contexte et une durée. Cela motive ici la sélection des parcours. Les quatre niveaux de priorité sont un choix de conception local. Pour évaluer la découverte d’une action, GOV.UK recommande une tâche réaliste formulée sans révéler la solution. Cette méthode éclaire le guidage UX. Un essai isolé par le développeur renseigne sur cette personne et cette session. [ISTQB, sections 2.2 et 2.3.1](https://istqb.org/wp-content/uploads/2024/11/ISTQB-CT-AcT_Syllabus_v1.0_2019.pdf) · [GOV.UK, conception des tâches](https://www.gov.uk/service-manual/user-research/using-moderated-usability-testing#design-the-tasks)

## Comment éprouver la première version

Avec `writing-skills`, jouer les mêmes situations dans des sessions neuves avant et après ajout des instructions. Conserver les formulations problématiques de départ, observer les comportements obtenus, puis reprendre les cas qui résistent sous pression. L’évaluation portera aussi sur le déclenchement dans le fork et sur une véritable session avec une personne, seule à même de juger si le guidage l’aide. [Méthode d’évaluation](../../../skills/writing-skills/SKILL.md#red-green-refactor-for-skills)

| Pression ou cas | Résultat observable attendu |
|---|---|
| Gros diff interne couvert, petit correctif reproductible ou règle métier à conséquences importantes | Respectivement zéro manipulation motivée, un parcours ciblé ou un parcours métier regroupant les comportements pertinents. L’agent connaît le travail couvert et demande l’accord sur le périmètre avant la première consigne. |
| Tests verts, échéance proche, « suivant », capture seule ou ancien `pass` GSD sans attribution humaine | Aucun scénario accepté implicitement. Aucun verdict global déduit. L’agent peut poursuivre une partie indépendante ou conserver le point en attente. |
| Découverte UX puis reproduction précise, utilisateur pressé | Une tâche à la fois. Le chemin reste à découvrir en UX. Le geste critique et le résultat attendu sont donnés pour la régression. La personne peut répondre librement. |
| « Ça marche, mais… », préférence, rôle absent ou essentiel bloqué | Les faits et les suites sont distincts. Le parcours peut rester partiel ou bloqué. Une réserve explicite nomme l’exposition restante. Une préférence seule ne produit aucun ticket. |
| Reprise après compaction, changement A → B, ou seul commit du rapport ajouté | La bonne version et les exclusions sont retrouvées. Seuls les parcours affectés ou incertains sont proposés à nouveau. La copie du rapport garde son identité distincte. |
| Remise SDD, remise `executing-plans`, ancien plan, diff natif ou phase GSD déjà active | L’offre ciblée intervient à la remise Superpowers prévue. Les deux producteurs conservent leur contrat. L’entrée directe fonctionne sans rapport. Aucune écriture GSD ni action d’intégration ne découle du verdict. |

La longueur des consignes et les estimations de temps pourront être affinées au premier essai réel. La livraison du skill, les modifications du fork et les évaluations comportementales constituent des travaux ultérieurs.

## Delivery Route

- Recommendation: Superpowers. Un plan durable couvre le skill autonome, les deux producteurs du rapport, la remise de branche et les évaluations avant/après.
- Confirmed route: Superpowers.
- Neutral artifact approval: la revue indépendante `/root/revue_spec_recette` a conclu `READY`. Le commanditaire a approuvé la spécification écrite par « J'approuve, continue ». SHA-256 du texte approuvé avant cette section : `22bd50eb01bad0f53de0ae9ddf66fb18803f552783222c5fd7bf7265ed8a3502`.
- Confirmation: le commanditaire a choisi « Superpowers » en réponse à la question sur la voie de planification de cette réalisation.
- Delivery output: une invocation de `superpowers:writing-plans`, consignée ci-dessous.
- Delivery review: approved (`/root/revue_routage_recette`, revue indépendante de l’invocation `writing-plans`, verdict `READY`).

### Invocation de planification

```text
Skill: superpowers:writing-plans
Spec: /Users/gamarsoft/.codex/superpowers/docs/superpowers/specs/2026-11-30--recette-fonctionnelle-humaine-guidee.md
Approved neutral spec SHA-256: 22bd50eb01bad0f53de0ae9ddf66fb18803f552783222c5fd7bf7265ed8a3502
Expected deliverable: un plan d’implémentation pour la première version approuvée.
Frontend packet entry: not applicable
Expected revision: not applicable
Expected descriptor SHA-256: not applicable
Approval reference: not applicable
Status and accepted limitations: not-required (expérience dans le chat existant)
```
