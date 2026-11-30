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
