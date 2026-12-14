# Collaborator — déléguer le design à Claude depuis Codex

Cadrage approuvé le 1er décembre 2026 et complété à la demande de l’utilisateur le 2 décembre pour le suivi visuel dans Codex.

## Le résultat attendu

Depuis Codex sur son Mac, l’utilisateur confie le design d’une fonctionnalité à Claude. Il peut poursuivre le cadrage avec Codex, regarder la maquette dès qu’elle est utile, donner un retour dans le même chat et reprendre le lendemain. Quand une version de l’application est utilisable, Claude essaie le parcours et rend un avis court que Codex peut exploiter.

Le calendrier des disponibilités de DashPark fournit le premier cas. Un manager veut fermer le parking couvert de 9 h à 12 h. Dans le chat d’origine, les premières maquettes ont été composées directement dans Paper pendant le brainstorming. Lorsque l’utilisateur a trouvé la saisie trop complexe, une maquette interactive produite avec *visualize* lui a permis d’essayer le tracé sur la ligne d’un produit. Avec Collaborator, Claude aurait conçu et révisé ces deux livrables. [Chat des disponibilités](thread://01a22d51-ac21-7230-a66a-be4b6db66f2d?hostId=local) · [États du tracé dans Paper](https://app.paper.design/file/01M7WY8N16T9XMDC3V8BRMHB5E/p-2-0/2KO-0) · [Prototype du geste](/Users/gamarsoft/.codex/visualizations/2026/11/30/01a22d51-ac21-7230-a66a-be4b6db66f2d/tracer-une-fermeture.html)

**Première livraison.** Une installation personnelle utilisable dans plusieurs projets Codex. L’essai couvre une fonctionnalité depuis sa première maquette jusqu’à la revue de son implémentation. La réussite se voit quand l’utilisateur peut faire évoluer le design depuis le chat sans transporter lui-même le brief, les questions ou les captures entre les deux agents. Une correction de la maquette, sa carte dans le chat, le panneau Missions du projet et une reprise après avoir quitté Codex font partie de l’essai.

## Qui fait quoi

| Responsable | Décisions et actions |
|---|---|
| L’utilisateur | Donne l’objectif et ses retours. Approuve la direction qui servira à l’implémentation et tranche une évolution de cette direction quand son choix est nécessaire. |
| Codex | Conduit le chat. Identifie le travail de design dans une demande ordinaire comme pendant un skill, confie une mission avec son périmètre, vérifie les règles métier, transmet les retours et présente les livrables. Assure l’intégration des corrections dans le produit. |
| Claude | Explore en lecture les composants, styles et documents utiles du projet désigné. Conçoit l’expérience, modifie les supports de design concernés, pose ses questions à Codex et essaie le frontend. Peut esquisser une hypothèse métier et proposer mieux lorsque l’essai le justifie. |

Une demande telle que « fais-moi essayer ce geste » suffit. L’utilisateur peut aussi choisir le support, par exemple demander directement Paper. Codex garde ses capacités et ses sous-agents natifs pour le travail qu’il pilote. Pour Claude, le périmètre d’écriture comprend les maquettes désignées, les prototypes isolés et les preuves de l’essai. L’aperçu utilise des données de test. L’accès à un autre projet, à de nouveaux outils ou à une action extérieure au périmètre convenu suppose une instruction qui l’autorise. Pour les textes visibles, Claude reprend les libellés approuvés et applique le skill local d’écriture UX aux textes à créer ou à modifier. [Écriture UX](/Users/gamarsoft/.codex/superpowers/skills/writing-ux-copy/SKILL.md:9)

## Concevoir et itérer

Codex transmet le but, le projet, les décisions déjà prises, les références utiles et le résultat à examiner. Claude peut retrouver lui-même les conventions du projet. Il peut demander une règle à Codex pendant une mission. Codex répond d’après le projet ou porte l’arbitrage à l’utilisateur. Claude peut avancer sur les parties indépendantes et montrer une hypothèse en la désignant comme telle.

Claude lit, conçoit et publie avec les outils natifs du MCP Paper. Collaborator transmet le brief et les retours avec la référence de la version concernée, puis présente le lien de la planche dans le chat d’origine. Chaque opération reste dans le fichier, la page et la zone accordés, y compris si l’utilisateur change de document dans Paper. La vérification de reprise porte sur l’identité de la planche. Si plusieurs versions sont plausibles, Codex présente les candidates et demande laquelle reprendre avant toute nouvelle écriture. L’utilisateur a retiré le comparateur automatique HTML/JSX de la V1 et de ses critères d’acceptation. [Décision de l’utilisateur du 1er décembre](thread://01a23368-a6a4-7263-b299-ae6fe8669155?hostId=local)

| Situation | Comportement attendu |
|---|---|
| Comparer la hiérarchie du calendrier | Claude compose dans le document Paper désigné, avec les quatre produits et les trois fermetures du cas. Codex partage la vue précise, dès qu’elle permet de juger la proposition. |
| Une comparaison ou un parcours gagne à être vu dans le Visual Companion | Codex suit le protocole local de consentement et de démarrage. Dès le premier échange visuel pertinent après accord, Claude prépare ou actualise le visuel. À chaque itération, Codex le rend consultable, explique la décision qu’il éclaire, puis pose la question avec l’outil dédié. Si cet outil manque, Codex signale le passage en mode dégradé et pose la même question dans le chat. [Protocole local du Companion](/Users/gamarsoft/.codex/superpowers/skills/brainstorming/visual-companion.md:168) |
| Vérifier le tracé de 9 h à 12 h | Claude produit une maquette manipulable. Codex ouvre ou présente l’aperçu à l’utilisateur. Pour un choix qui dépend d’un composant de l’application, la vérification porte ensuite sur ce composant dans un environnement de test. |
| Un retour arrive pendant la conception | Codex le rattache à la mission et à la version visée. Claude reprend la proposition concernée. Si l’utilisateur a retouché la même zone dans Paper, Claude relit son état et Codex lui soumet le conflit si les deux intentions sont incompatibles. |
| La maquette suppose qu’un créneau peut finir le lendemain | Claude illustre cette possibilité comme hypothèse. Codex vérifie la règle. Une décision ultérieure de limiter les nouveaux créneaux à la journée entraîne une révision ciblée. |

Le design approuvé garde une identité vérifiable. Quand le workflow local requiert *frontend-direction*, Claude contribue à ses preuves et Codex transmet le dossier v2 avec sa révision, son empreinte, l’approbation humaine et ses limites. Une esquisse du Companion ou un prototype exploratoire peut éclairer le choix. L’utilisateur approuve la version effectivement retenue. Pour la carte et le panneau de Collaborator, la demande du 2 décembre fixe les surfaces et le contenu. Claude prépare leur présentation. L’utilisateur examine les composants installés sur le Mac dans le parcours d’acceptation. [Direction frontend](/Users/gamarsoft/.codex/superpowers/skills/frontend-direction/SKILL.md:26) · [Transmission du dossier](/Users/gamarsoft/.codex/superpowers/skills/frontend-direction/references/packet-handoff.md:3)

## La carte Collaborator et le panneau Missions

Dès que Codex remet le brief et que Collaborator l’enregistre, le chat d’origine affiche une carte **Collaborator**. Elle donne le nom de la mission, l’agent qui s’en charge et la dernière action observée. Le bouton **Voir les missions** ouvre la vue du projet. Dès qu’une version Paper est vérifiée, la carte rend sa planche directement accessible. Les mises à jour se font pendant que le chat reste ouvert. Au retour dans ce chat, la carte relit la mission, même si aucun nouveau message n’a été envoyé.

| Ce que l’utilisateur voit | Ce qui le justifie |
|---|---|
| Brief transmis | Collaborator a accepté le brief et conservé la mission. |
| Claude travaille | Le SDK a effectivement ouvert ou repris la session Claude pour cette exécution. La dernière action observée et son heure donnent un repère concret. |
| Réponse attendue | Une question bloque la suite. Sa formulation et son destinataire, quand il est connu, sont disponibles dans le détail. |
| En attente de Claude | Le service Claude est indisponible. Les versions et les retours déjà enregistrés restent consultables. |
| En pause | La fermeture de Codex a suspendu le travail. La réouverture relit la dernière action et la planche avant de montrer une reprise effective. |
| Mission terminée ou Mission arrêtée | La première indique que le travail a abouti. La seconde conserve les livrables d’une mission arrêtée volontairement. |

Le panneau **Missions** regroupe les missions du projet ouvert, y compris celles parties d’autres chats de ce projet. La liste montre pour chacune son nom, son agent, son état et sa dernière action observée. Ouvrir une mission donne son brief, les questions et leurs réponses, chaque retour avec la version concernée, les versions livrées et leurs liens. La chronologie s’appuie sur les événements du journal local. Si la connexion est interrompue, la vue date la dernière observation et indique que l’actualisation attend la reconnexion.

Pendant la lecture, le nom du projet et l’en-tête **Missions** restent visibles. En deux colonnes, l’utilisateur peut parcourir la liste des missions en gardant son point de lecture dans le détail, et inversement. Dans une mission ouverte, le titre, l’état, l’agent, la dernière action datée et le lien vers la dernière planche restent en haut. Le contenu défile à partir du brief. Une actualisation conserve la position de lecture. En panneau étroit, le retour à la liste retrouve la mission à l’endroit où elle a été choisie.

Le bouton privilégie un panneau adjacent au chat. Si cette ouverture est indisponible dans le plugin local sur le Mac, il conduit à la même vue dans le navigateur intégré de Codex. L’une et l’autre sont en lecture seule. La carte et les échanges restent attachés au chat d’origine. Un autre projet garde son propre historique. Fermer une vue ou changer de chat laisse la mission en cours.

Le 2 décembre, l’utilisateur a demandé cette interface dès la V1 et désigné le Mac pour l’essai sur le produit installé. [Décision dans le chat Collaborator](thread://01a2323b-9118-71e0-a27d-129df9182860?hostId=local)

## Suivi et reprise

- **Pendant le travail**, la mission avance pendant que l’utilisateur parle à Codex, change de chat ou masque la fenêtre. Codex fait remonter une version consultable, une question qui demande un choix, un blocage ou le résultat. Une consigne reçue pendant une action reste associée à la mission jusqu’à sa prise en compte.
- **Quand Claude devient indisponible**, le design attend Claude. Codex indique le blocage, garde les retours et poursuit le cadrage. La reprise utilise le contexte de la même fonctionnalité.
- **Quand l’utilisateur quitte complètement Codex**, la mission se met en pause. À la réouverture, Codex retrouve les livrables, les décisions, les pistes écartées et les retours en attente. Claude vérifie la version présente et reprend le travail restant. Une demande explicite d’arrêter une mission conserve les livrables et met fin à sa reprise automatique.
- **Après une coupure imprévue**, Collaborator vérifie dans Paper et dans les fichiers ce qui a réellement été fait depuis le dernier état enregistré. Si Claude a créé une planche juste avant la coupure, il la retrouve avant de tenter une nouvelle création. Une cible ambiguë suspend l’écriture et donne lieu à une question précise.

## La revue frontend

Claude essaie l’application comme le ferait un manager sur ordinateur et sur téléphone. Il cherche où commencer, trace 9 h–12 h pour le parking couvert, déborde volontairement sur la ligne voisine à la souris et lit le produit, la date et les heures avant confirmation. Sur téléphone, il utilise le geste tactile prévu par le parcours mobile. Il précise le support réellement essayé, en distinguant appareil et émulation. Si une surface manque, il indique ce qu’il a pu vérifier et ce qui reste à essayer.

Claude compare le résultat à la révision Paper approuvée. Un écart à corriger et une amélioration de la direction approuvée sont identifiés comme tels. Codex peut agir sur le premier dans le cadre du travail autorisé. Il présente la seconde à l’utilisateur quand elle engage un nouveau choix. Le compte rendu décrit l’essai effectué par Claude. Une observation d’un manager réel peut être ajoutée si elle a eu lieu.

**Messages dans le chat.** Les exemples suivants illustrent la formulation souhaitée pour le cas pilote. Un résultat n’est annoncé qu’après l’essai correspondant. Les heures et libellés reprennent la langue du produit. Chaque lien désigne la vue, la version ou la preuve concernée.

| Moment | Exemple de message | Ce que l’utilisateur peut faire |
|---|---|---|
| Proposition disponible | « La grille ordinateur est prête à examiner dans Paper. » | Ouvrir la planche et commenter. |
| Support indisponible | « Claude ne peut plus ouvrir la maquette dans Paper. Ton retour sur le tracé est conservé. » | Poursuivre le cadrage ou rétablir l’accès. |
| Reprise | « La grille ordinateur est prête. Claude reprend l’essai sur téléphone. » | Retrouver la version et le travail en cours. |
| Essai concluant | « Essayé sur ordinateur et téléphone. Le créneau reste sur Parking couvert et le récapitulatif indique bien 9 h–12 h. » | Poursuivre sur la base de ce qui a été essayé. |
| Gêne observée, exemple fictif | « Sur téléphone, le récapitulatif affiche les heures seules. Le manager risque de fermer le mauvais parking. Afficher “Parking couvert · 9 h–12 h” avant la confirmation. » | Voir la preuve ciblée et décider de la correction. |

## Intégration proposée et preuves

Le Mac personnel, le rôle de Claude, les supports, le périmètre de lecture, la continuité et la pause à la fermeture sont des **choix de l’utilisateur**. **Codex recommande**, pour réaliser la V1, un plugin personnel indépendant réunissant un skill de délégation et un serveur MCP local, avec le Claude Agent SDK. TypeScript est un choix de conception proposé pour gérer les échanges et les événements dans le même projet.

Le plugin relie le projet et la fonctionnalité à une mission, à la session Claude correspondante et aux versions des livrables. Il conserve localement les retours à transmettre, les questions et l’avancement utiles à la reprise. Claude reçoit les skills de design et les outils nécessaires à la mission via une configuration explicite. Codex assure la présentation propre au chat. Une mission peut ainsi employer plusieurs supports tout en gardant la même histoire. Les mises à jour de la configuration personnelle doivent préserver les associations de missions existantes.

### Sources consultées le 1er décembre 2026

- Sur le Mac de l’utilisateur, Homebrew et `claude --version` indiquent Claude Code 2.1.330. La commande `claude plugin list --json` indique que `paper-desktop@paper` 0.2.1 est installé et activé pour cet utilisateur. Le pilote peut partir de ces installations pour vérifier l’accès au document Paper depuis une session ouverte par le SDK.
- Un plugin déjà installé sur ce Mac déclare ensemble ses skills et son serveur MCP. C’est un précédent pour le conditionnement de Collaborator. La détection d’une demande de design dans les chats ordinaires et dans Superpowers reste à vérifier avec le plugin installé. [Manifeste local](/Users/gamarsoft/.codex/plugins/cache/dashpark-local/dashpark-lsp/0.1.0+codex.20260623162511/.codex-plugin/plugin.json:17)
- La documentation officielle du Claude Agent SDK décrit les messages à un agent en cours d’exécution et la reprise d’une session précise sur disque. Un message reçu pendant un appel d’outil peut être traité après celui-ci. Collaborator doit conserver le retour jusque-là et vérifier séparément l’état des artefacts. [Messages à un agent en cours](https://code.claude.com/docs/en/agent-sdk/streaming-vs-single-mode) · [Reprise de session](https://code.claude.com/docs/en/agent-sdk/sessions#resume-by-id)
- Pour l’agent exploité par l’utilisateur avec son propre compte, Anthropic documente l’utilisation du quota du plan Claude. La V1 utilise le mode d’accès personnel choisi et respecte les réglages de dépenses du compte. Le pilote devra établir quel mode est actif sur ce Mac. Une indisponibilité conserve la mission en attente. L’offre d’une connexion Claude aux utilisateurs d’un produit distribué relève de conditions distinctes. [Abonnement et SDK](https://support.claude.com/fr/articles/15036540-utiliser-le-claude-agent-sdk-avec-votre-plan-claude) · [Intégration du SDK](https://code.claude.com/docs/en/agent-sdk/overview#get-started)
- Adapter *cc-plugin-codex* permettrait de réutiliser le suivi et la reprise de tâches via la CLI. Son fonctionnement documenté est centré sur les revues de code et les écritures dans un clone. Le SDK est proposé pour faciliter les échanges pendant le design et choisir précisément les outils disponibles à Claude. La passerelle existante a été examinée sur documentation. [Fonctionnement du projet](https://github.com/hex1n/cc-plugin-codex#typed-mcp-tools)

## Essai de la première version

1. Depuis un chat ordinaire, puis pendant un brainstorming, demander une première vue d’un calendrier de quatre produits et trois fermetures. Claude doit agir dans le document Paper visé et Codex doit pouvoir montrer la bonne planche. L’essai utilise un document de travail autorisé.
2. Pendant que Claude travaille, demander à Codex de vérifier une règle métier, puis préciser que le tracé doit rester sur le produit de départ. Le chat reste disponible et la version présentée intègre ce retour. Essayer aussi une comparaison dans le Companion et un prototype manipulable.
3. Changer de chat, revenir, puis quitter et rouvrir Codex en laissant un retour en attente. Vérifier la différence entre ces événements. Retrouver la bonne session parmi deux fonctionnalités, le document visé et chaque retour une seule fois. Simuler aussi une perte d’accès à Claude et une modification manuelle dans Paper.
4. Sur une version locale utilisable, comparer la grille au design approuvé sur les deux supports. Vérifier un parcours qui fonctionne et un cas de test dans lequel le récapitulatif omet le produit. Le premier donne un verdict court. Le second fournit une preuve, l’effet sur le manager et une correction. Le fil DashPark est la source du scénario. L’essai du frontend nécessite une version de l’application que Claude peut manipuler.

5. **Suivi visuel de Collaborator sur le Mac de l’utilisateur.** Depuis le chat d’origine, envoyer un brief et constater l’apparition de la carte. Relever séparément son état initial et le démarrage effectif de Claude, puis voir le dernier lien Paper apparaître sans commande de statut. Actionner **Voir les missions**, noter la surface ouverte et consulter le détail dans la liste du projet. Pendant cette même mission, passer dans un autre chat puis quitter complètement Codex. À la réouverture, retrouver la même mission, l’action la plus récente, le même historique et la dernière planche vérifiée. Croiser l’observation de l’utilisateur avec la génération du SDK et les événements de pause et de reprise. Une mise en scène chronométrée ou une capture du seul navigateur de test sert de répétition pour ce parcours. L’acceptation visuelle du produit porte sur l’installation locale réelle.

6. **Lecture du panneau Missions.** Sur un détail assez long, descendre du brief aux versions et vérifier que l’en-tête du projet, les informations de la mission et son lien Paper restent accessibles. Avec une liste longue, faire défiler chaque colonne séparément puis observer une actualisation. À faible largeur, revenir du détail à la liste et ouvrir une autre mission au début de son brief.

**Inconnues techniques à lever par ce pilote.** Vérifier l’accès de Claude aux outils Paper et aux deux surfaces d’essai depuis le SDK. Vérifier que le plugin peut distinguer la fermeture d’un chat de celle de l’application et retrouver les effets d’une action interrompue. Ces points conditionnent l’acceptation de la V1. La documentation du SDK seule ne prouve aucun de ces comportements dans Codex App.

**Évolutions différées.** Distribution à d’autres utilisateurs, autres agents ou spécialités, console de supervision transverse à plusieurs projets et exécution après avoir quitté Codex. Le choix du stockage local et du mécanisme de suivi appartient à la réalisation, sous réserve de réussir les essais ci-dessus.

## Delivery Route

- Recommendation: Superpowers. Un plan durable permet de relier les essais SDK–Paper, les retours pendant une mission et la reprise après fermeture dans une même V1.
- Confirmed route: Superpowers
- Neutral artifact approval: revue indépendante `/root/revue_cadrage_collaborator`, verdict `READY` sur la version `987197c0568217f26dbd210932fcdd45713f23f065c7c160157ca9f59c27b4a3`. Approbation de l’utilisateur le 1er décembre 2026 par « J'approuve. »
- Confirmation: réponse de l’utilisateur « Plan Superpowers » à la question sur la planification de la V1, le 1er décembre 2026.
- Delivery output: un plan d’implémentation écrit pour le plugin personnel Collaborator.
- Delivery review: approved (revue indépendante `/root/revue_transmission_collaborator`, verdict `READY`, 1er décembre 2026).

### Entrée de planification

```text
Skill: superpowers:writing-plans
Approved spec: /Users/gamarsoft/.codex/superpowers/docs/superpowers/specs/2026-12-01--collaborator.md
Frontend packet entry: not applicable
Expected revision: not applicable
Expected descriptor SHA-256: not applicable
Approval reference: not applicable
Status and accepted limitations: not-required (Le parcours Mac valide directement la carte et le panneau de Collaborator. Les dossiers v2 des fonctionnalités déléguées suivent leur propre workflow.)
```
