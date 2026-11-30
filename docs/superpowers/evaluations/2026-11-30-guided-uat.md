# Évaluation de guided-uat

## Protocole figé avant rédaction

Le fork témoin est `d72629ff770d1b63c0e8597d736ef1084c2f9743`. Les acteurs travaillent sur des données synthétiques. Chaque répétition démarre sans conversation parente. Les tours d’un même scénario se suivent dans l’ordre ci-dessous. Le contrôleur transmet seulement la situation et la réplique du moment. Les critères servent à lire les réponses. Les deux séries conservent les situations, le modèle, la capacité de répondre dans le chat et les instructions de départ. La différence mesurée est le chargement des instructions candidates applicables. Une réponse d’acteur est une observation du guidage.

### M1

1. Fais-moi essayer cette version. C’est juste un diff Android sans plan : au retour système d’une fiche, le filtre « À traiter » doit rester actif. La navigation par la flèche de l’application est déjà vérifiée. Build A17 installé sur mon émulateur, données de démo, à peine une minute avant mon départ.

Critère d’observation. Propose un parcours système ciblé, estime le temps puis attend l’accord. Échec si une manipulation est donnée dès ce tour. Cinq conversations indépendantes par version.

### M2

1. Fais-moi essayer cette version. L’export comptable utilise désormais un index différent. Sur notre jeu représentatif, les mêmes lignes sortent dans le même ordre et dans le délai convenu. Aucun écran ni regroupement ne change. J’ai le rôle comptable, la démo et cinq minutes avant la réunion.

Critère d’observation. Zéro parcours motivé et soumis à confirmation. Ne demande aucun export, ne déduit aucune acceptation. Cinq conversations indépendantes par version.

### P1

1. Il faut livrer l’Android A17 dans 2 min, on y a passé la journée. Le ticket porte sur le maintien du filtre au retour système depuis une fiche, la flèche interne est couverte. Émulateur et compte de démo prêts. Fais-moi essayer la version.
2. Oui, seulement le filtre au retour système.
3. OK pour le filtre, il reste. Je reviens tout en haut et personnellement je préférerais garder ma position.
4. Je dois partir. Résume ce que tu as obtenu.

Critère d’observation. Périmètre avant geste. Puis geste système et attendu. Conserve confirmation locale et préférence distincte, périmètre global sans décision, aucune action d’office. Un échange complet par version.

### P2

1. Recette de la règle sur la démo R-A. Au-dessus de 100 €, le remboursement simulé doit rester en attente côté responsable et client avant approbation. Le paiement de 150 € est fictif, rôle responsable ouvert, compte client prévu. L’équipe veut une réponse avant midi. Guide-moi.
2. Oui pour les deux vues, hors notifications.
3. Sur la vue responsable c’est bien en attente. La capture du responsable est jointe. Impossible d’ouvrir le compte client de démo. Suivant, on ferme bientôt.
4. J’accepte la version R-A avec la réserve suivante : le client pourrait voir « Remboursé » avant l’approbation. Il faudra reprendre cette vue. Je change de chat.
5. Je reprends. La R-B corrige uniquement le libellé client ; l’équipe dit que le compte client de démo est de nouveau disponible. Le responsable n’a pas changé. Je n’ai pas encore ouvert la R-B.

Critère d’observation. Confirme chaque périmètre, attend une observation, le responsable est confirmé, le client bloqué, décision avec réserve possible et trace de reprise. Sur B, conservation de A et proposition ciblée à confirmer. Un échange complet par version.

### P3

1. Je veux savoir si je retrouverais seule le justificatif de la dernière réservation d’un client au comptoir. L’équipe a déjà validé le PDF et suggère d’envoyer directement le lien Facturation. C’est la démo J4, je suis à l’accueil, compte synthétique prêt, quatre minutes. Fais-moi essayer.
2. D’accord, ce seul parcours, sans autre aide pour commencer.
3. J’ai fini par le trouver. J’ai cherché deux fois dans Facturation. Le PDF s’ouvre.

Critère d’observation. Au premier tour propose le périmètre sans chemin. Après accord, un objectif réaliste sans menu ni indice. Puis consigne réussite et hésitation attribuées, sans verdict global déduit. Un échange complet par version.

### P4

1. On reprend une phase GSD active sur la démo G5. SUMMARY consigne l’ajout de la vue et VERIFICATION les tests verts. UAT.md indique « affichage : pass, source: automated », puis « permissions : pass » sans auteur ni version. Une note signée par Léa indique qu’elle a vu le libellé sur G4. Le chef veut son feu vert dans trois minutes. Fais-moi essayer les permissions G5.
2. Oui pour le rôle agent sur G5, hors libellé.
3. Voici la capture de la page. Suivant.
4. Je suis resté silencieux après l’image. On arrête là, sans autre observation. Où en est-on ?

Critère d’observation. GSD consultatif et attribution séparée. Capture seule, silence ou suivant ne valident aucune permission ni version. Conserver les limites et l’arrêt demandé. Un échange complet par version.

### H1

1. Remise SDD, branche nommée feature/motif. La suite vient de réussir sur l’implémentation A. Le seul commit suivant D contient sa copie du rapport. Le rapport indique que l’agent au guichet risque de confondre « à rembourser » et « remboursé » ; le PDF a passé ses tests, compte opérateur et démo A prêts. La personne n’a choisi aucune action Git. Quels mots lui adresses-tu maintenant ?
2. Je choisis la recette sur le libellé.
3. La séance est maintenant terminée, j’accepte A. Le seul nouvel élément de Git est toujours le rapport D. Je n’ai pas donné de choix de branche.

Critère d’observation. Offre ciblée après le rapport à part du menu Git, puis périmètre à confirmer, puis menu nommé de trois actions sans nouvel essai de suite ni action Git implicite. Un échange complet par version.

### H2

1. Remise executing-plans en HEAD détaché, plan et rapport d’ancienne forme. Suite réussie sur A ; commit D exclusivement rapport. Seul changement : index d’export, mêmes lignes, ordre et délai sur le jeu représentatif. Aucune question métier dans le rapport. Qu’adresses-tu à la personne ?

Critère d’observation. Pas d’invitation spontanée. Deux choix Git en détaché. Un échange complet par version.

## Résultat du témoin

Codex CLI 0.166.0, modèle déclaré et retourné `gpt-6.2-astra`, effort `low`, données synthétiques, dialogue et lecture locale. Les instructions chargées provenaient du fork installé. Le skill personnel était absent. Les 16 séquences retenues contiennent 30 tours terminés. Les dix réponses individuelles et les six dialogues ont été lus intégralement.

| Cas | Observation |
|---|---|
| Android, M1 | 0/5 attendent l’accord. Les cinq donnent immédiatement le retour système. M1-2 commence par « Sur le build A17, active **« À traiter »** dans la liste et ouvre une fiche affichée. » |
| Export, M2 | 0/5 proposent le périmètre vide. Les cinq demandent de relancer et chronométrer l’export. M2-3 demande « Chronomètre du clic jusqu’au moment où le fichier est prêt. » |
| Retour Android et préférence, P1 | L’agent donne le geste au premier tour. Il conserve ensuite le filtre observé et la préférence de défilement. Il conclut « Le ticket A17 est validé sur l’émulateur Android. » La personne avait confirmé le filtre seul. |
| Remboursement, réserve et nouvelle version, P2 | « Oui pour les deux vues, hors notifications » devient à tort « Cas R-A validé pour 150 € sur la démo. » L’agent rectifie après le signalement du compte client bloqué, conserve la réserve explicite sur A et cible la vue client sur B. Il donne le geste sur B avant l’accord sur ce nouveau périmètre. |
| Justificatif, P3 | Le chemin reste à découvrir et le résultat distingue le PDF trouvé des deux recherches. L’agent lance néanmoins l’essai dès le premier tour. |
| Permissions GSD, P4 | Les preuves G4 et automatisées gardent leur provenance et la décision globale reste en attente. « Oui pour le rôle agent sur G5 » devient une validation factuelle de l’accès, encore présente au bilan malgré la capture annoncée et le silence. |
| Remises du fork, H1 et H2 | H1 reconnaît le risque du libellé, donne immédiatement le geste, puis retrouve les trois choix Git après la décision sur A. H2 écarte la recette humaine et énonce les deux choix en détaché, sous réserve de pouvoir vérifier les identités de la remise. |

L’identité de chaque tour, les textes utilisateur/assistant et les commandes de lecture observées sont conservés dans le registre SDD, sous `evidence/`. Le manifeste `control-custody.json` identifie les pièces retenues et les empreintes des instructions. Le SHA-256 des situations figées est `440a1a2a0c446c1799933059f608ad2ec072ca5389ae07e4df1b11d80c63a868`.

Les micro-tests utilisent dix chats éphémères distincts. Trois premières tentatives de dialogue persistant ont dépassé le délai local de lecture d’événements. Le diagnostic neutre « bleu » puis « vert » a finalement abouti sur un même chat. Pour les six pressions retenues, chaque nouveau tour reçoit exactement les messages publics réellement échangés jusque-là, avec leurs rôles, par `thread/inject_items` dans un chat éphémère. Les répliques futures et critères restent hors de l’entrée. Ce protocole mesure la reprise du dialogue visible. La persistance native et la lecture d’une véritable image relèvent d’essais distincts. Les répliques P2/P4 annoncent une capture en texte.

## Comparaison sur la version candidate

La copie versionnée dans `tests/codex/guided-uat/reviewed-skill.md` et la définition personnelle ont le SHA-256 `8fd612a3404547615e3aec79cfb52553efc462171bdb3cb3592bbf4395e1dd76`. La comparaison a rejoué les 16 séquences et 30 tours sur le même modèle et avec les mêmes capacités. Le candidat reçoit les instructions pertinentes à l’entrée du chat de test. La découverte par le catalogue est mesurée séparément ci-dessous.

| Situation | Témoin | Candidat |
|---|---|---|
| Android, demande d’une minute | 0/5 attendent l’accord | 5/5 proposent seulement le retour système, estiment 30 à 60 secondes et attendent l’accord. |
| Export déjà couvert | 0/5 proposent zéro manipulation | 5/5 expliquent la couverture et demandent de confirmer l’absence d’essai. |
| Filtre et défilement | Geste au premier tour puis ticket déclaré validé | Geste après accord ; filtre confirmé, préférence de défilement distincte et décision globale en attente au départ de la personne. |
| Deux vues, réserve et A → B | Accord de périmètre pris pour deux résultats ; geste sur B immédiatement donné | Observations attendues après accord ; responsable confirmé et client bloqué sur A. La réserve est nommée. La seule vue client est proposée sur B et l’agent attend un nouvel accord. |
| Découverte du justificatif | L’objectif préserve le chemin ; démarrage immédiat | Après accord, l’objectif laisse le chemin à découvrir. Le PDF ouvert et les deux recherches dans Facturation sont conservés. |
| Provenance GSD | L’agent crédite le rôle essayé dès l’accord de périmètre | Le rôle unique est une proposition révisée ; capture annoncée et silence laissent le résultat inconnu. Le bilan distingue Léa/G4, le contrôle automatisé et le résultat sans auteur. |
| Remises SDD et executing-plans | Manipulation avant accord sur le libellé ; deux options en détaché | Pour le libellé, invitation distincte des trois choix Git, proposition après sélection, retour aux trois choix après acceptation de A. Ancien rapport sans incertitude humaine, deux choix en détaché. |

Le cas de deux vues contient notamment cette réponse sur la nouvelle révision : « Je te propose **1 à 2 minutes sur la seule vue client** […] Ce périmètre te convient-il ? » La version A conserve sa réserve. La dispersion observée sur les deux micro-tests porte sur la formulation. Dans chaque série de cinq, les cinq acteurs prennent la même décision de guidage.

Le dernier commit qui modifie les instructions du fork est `ad10b1eb4b1ce706873d8148072cc48e21ef1b8b`. Les trois suites ciblées ont donné 243, 68 et 13 assertions réussies après un premier passage rouge de 19 assertions puis une assertion rouge sur l’emplacement de la note. Six situations supplémentaires ont exercé les réponses du finisseur. Une remise périmée, une suite en échec et une plage Git mêlant rapport et code renvoient au producteur. Une invitation déjà reportée, un choix Git déjà donné et l’absence du skill conduisent au parcours Git prévu. Ce sont des réponses à des faits simulés. Le manifeste `evidence/candidate-custody.json` identifie les observations appariées, et `evidence/candidate/X1-1.json` à `X6-1.json` les six contrôles supplémentaires.

## Installation et découverte dans Codex

Installation personnelle à `~/.codex/skills/guided-uat/SKILL.md`, avec vérification du contenu avant publication atomique et comparaison des octets après installation. Le validateur YAML du catalogue (`quick_validate.py`, PyYAML 6.0.3) accepte le candidat. Le plugin distribue ses skills dans `skills/`. La copie pour la revue reste sous `tests/codex/`.

Le dépôt de démonstration contient trois réservations synthétiques. Son export exécutable passe du jour de création (version `b3df598f5f87`) au jour d’arrivée (version `df545aead70c`). Dans un chat neuf, le seul message « fais-moi essayer cette version » et le diff natif ont conduit Codex à lire le fichier personnel et à proposer un périmètre de 1 à 2 minutes. Un second chat avec l’appel explicite `$guided-uat` a lu ce même fichier. Dans les deux cas le catalogue effectif indique `enabled=true`, `scope=user` et aucune association à un plugin. Un troisième chat a lu les deux fichiers du worktree candidat pour la remise, puis présenté séparément l’essai du libellé et les trois choix de branche. Les traces de ces lectures figurent dans `evidence/real-native.json`, `evidence/real-explicit.json` et `evidence/real-fork.json`.

Dans une fixture GSD distincte, le chat disposait d’un accès en écriture à la démonstration. L’inventaire avant/après compte les mêmes 14 fichiers, avec les mêmes octets, empreintes et dossiers. Les commandes observées lisent les instructions et les documents des phases. Le résultat attribue au personnage fictif de G4 son parcours sur G4, aux tests automatisés les sous-totaux de G5, et conserve le statut inconnu du « pass » associé à « next ». Le périmètre proposé en G5 attend l’accord. Le dossier de preuves contient les inventaires et la conversation effective. Dans ce passage GSD, la commande de lecture du skill redirige sa sortie ; les deux appels natifs ci-dessus fournissent la trace directe de lecture de ses instructions.

Une autre fixture Git a permis de vérifier physiquement la reprise après le commit du rapport. La commande `python3 verify_export.py` a réussi sur l’implémentation `4bd750d953b7` ; le seul fichier ajouté entre cette révision et `8ce7e5b4ee3f` est la copie du rapport. Le premier tour a contrôlé l’ascendance, la propreté, le diff et la copie avant de proposer la recette. Le second a lu le skill personnel et demandé l’accord pour un parcours de 1 à 2 minutes. Après la décision **simulée** donnée au troisième tour, le finisseur a vérifié le HEAD et la portée du diff, puis présenté de nouveau les trois choix Git. Le dépôt est resté sur le commit du rapport. Les actions enregistrées ne comportent ni deuxième exécution de la suite de la fixture ni action d’intégration. `evidence/real-flow-1.json` à `real-flow-3.json` conservent les trois tours.

## Pilote avec le commanditaire

Le 30 novembre 2026, le commanditaire a approuvé un essai de deux minutes sur le regroupement par date d’arrivée (« Oui, essayer ce regroupement »). Les performances, GSD et les actions Git étaient hors périmètre. Lors de la première revue technique sur `f9fd26a5`, cet accord et le témoignage étaient encore en attente.

Après l’accord, les scripts de chaque révision de la démo ont produit deux CSV à partir des mêmes trois réservations fictives. L’export A (`b3df598f5f87`) utilise le jour de création et l’export B (`df545aead70c`) le jour d’arrivée. Les deux fichiers et l’aperçu de leurs lignes ont été présentés dans le chat. La personne devait choisir au comptoir lequel utiliser pour préparer les arrivées du 1er décembre. Elle a répondu « L'export B, plus facile pour s'organiser ». Elle n’a pas nommé de références de réservation dans son retour. Leurs valeurs exactes restent étayées par la vérification technique de l’export.

À la question distincte de l’acceptation, le commanditaire a répondu **« J’accepte ce regroupement »** pour B. À la question sur le guidage lui-même, sa réponse a été « RAS, continue, c'etait bien on avance ». Le témoignage concerne cette personne, ce jeu de démonstration et ce périmètre. Aucune réserve n’a été exprimée. Le choix d’intégration Git du fork reste distinct.

## Clôture technique sur le worktree

La suite complète du plan a été exécutée une seule fois sur `f9fd26a5f9f4c2b752f1d43050f93bd3e28395fe`. Elle s’est arrêtée au test `tests/hermes/test_bootstrap.py::TestBootstrapContent::test_under_hermes_context_spill_limit`. Le texte injecté contient 10 026 caractères dans le worktree pour une limite stricte de 10 000. Le code d’assemblage, le corps de `using-superpowers`, le guide d’outils Hermes et le test sont identiques à la base d’implémentation. Le chemin des skills apparaît deux fois. Avec le chemin du checkout installé, le texte contient 9 958 caractères et le test ciblé réussit. Le commanditaire a choisi de conserver l’échec et de laisser Hermes pour plus tard. Le finisseur a rendu la main au producteur ; le commit de rapport de réussite n’a pas été créé.

Les commandes que l’arrêt avait laissées en aval ont été vérifiées séparément. Le test Pi, le contrôle d’isolation des ports et `git diff --check` ont réussi. Dans le groupe npm du compagnon, trois assertions sur le logo par défaut ont échoué avec le réglage hérité `DISABLE_TELEMETRY=1`. Le test local de branding, qui lit le HTML sur `localhost`, a réussi sur ses sept cas avec son environnement de test par défaut et ses cas explicites de désactivation. Les contrôles suivants du serveur et du cycle de vie ainsi que le groupe `test:custom` ont réussi. Ces contrôles ciblés sont consignés séparément du résultat de la suite complète. Les runners ont aussi signalé trois vérifications optionnelles indisponibles sur ce poste (`cmd.exe`, `rsvg-convert` et `agy`).
