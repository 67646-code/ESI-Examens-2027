# Développement III — Préparation de la défense

Questions et situations proposées à partir des exigences actuelles, **pas d’anciens sujets**. Aucun exercice résolu ici. Aucun programme, test ou benchmark lancé ; aucun code personnel inspecté. Préparer avec le code et les travaux que tu as réellement remis, sans supposer qu’un exemple de cours décrit ton implémentation.

Sources principales : [organisation](https://poesi.esi-bru.be/mod/resource/view.php?id=257), [grille indicative](https://poesi.esi-bru.be/mod/resource/view.php?id=258), [Quoridor](https://poesi.esi-bru.be/mod/resource/view.php?id=1987). La défense comprend des modifications sans IA ; la documentation autorisée reste à confirmer avec JDK.

## Première préparation : expliquer et retrouver

Choisir un coup normal de Quoridor, puis un coup refusé. Pour chacun, retrouver directement les classes concernées et expliquer :

1. d’où vient l’action utilisateur ;
2. ce que le contrôleur transmet et ce que la façade accepte ou refuse ;
3. quelle classe porte réellement la règle du jeu ;
4. quel état est modifié, ou doit rester inchangé en cas de refus ;
5. qui notifie les vues et comment celles-ci se mettent à jour ;
6. quelles informations sont conservées pour Undo/Redo ;
7. quel test du modèle vérifie le contrat et ce que ce test ne démontre pas.

Faire ensuite le même parcours sur une fonctionnalité d’ASCII et une de Météo. S’entraîner à expliquer une méthode sans lire son commentaire, puis chaque condition de cette méthode. Ce travail prépare les minima de défense annoncés ; il ne constitue pas un contrôle de réussite du projet.

## Scénarios de révision ciblés

| Sujet | Travail à préparer | Référence |
|---|---|---|
| Façade | Expliquer pourquoi le contrôleur ne peut pas modifier librement l’état du modèle ; repérer ce que chaque méthode publique garantit | Organisation, projet §3.1 ; [Façade](https://poesi.esi-bru.be/mod/resource/view.php?id=261) |
| Command | Décrire les états avant/après un coup, son annulation et sa réexécution ; séparer historique et logique métier | [Command](https://poesi.esi-bru.be/mod/resource/view.php?id=268), [ASCII 3](https://poesi.esi-bru.be/mod/resource/view.php?id=277), projet §3.3 |
| Observer | Dessiner les dépendances ; justifier pourquoi le modèle connaît une interface d’observation plutôt qu’une vue concrète | [Observer](https://poesi.esi-bru.be/mod/resource/view.php?id=269), [Météo 3](https://poesi.esi-bru.be/mod/resource/view.php?id=278), p. 2–4 |
| JavaFX | Identifier scène, conteneurs et composants ; expliquer le trajet d’un événement et les responsabilités de chaque classe | [Bases](https://poesi.esi-bru.be/mod/resource/view.php?id=265), [événements](https://poesi.esi-bru.be/mod/resource/view.php?id=266), [Météo 2](https://poesi.esi-bru.be/mod/resource/view.php?id=276) |
| Composite | Expliquer comment une forme et un groupe partagent un contrat ; raisonner sur un groupe imbriqué et son déplacement | [Composite](https://poesi.esi-bru.be/mod/resource/view.php?id=267), ASCII 3 |
| Regex | Décomposer une commande, expliquer les groupes capturants et la gestion d’une entrée invalide | [Regex](https://poesi.esi-bru.be/mod/resource/view.php?id=262), [ASCII 2](https://poesi.esi-bru.be/mod/resource/view.php?id=274), p. 3 |
| OO/UML | Relier diagramme et code : interface, abstraction, héritage, association, composition, visibilité, multiplicité | [OO](https://poesi.esi-bru.be/mod/resource/view.php?id=260), [modélisation](https://poesi.esi-bru.be/mod/resource/view.php?id=270), aides UML |
| Génériques/lambdas | Expliquer les types et interfaces fonctionnelles réellement utilisés ; reformuler une lambda et son rôle sans changer son comportement | [Génériques](https://poesi.esi-bru.be/mod/resource/view.php?id=263), [lambdas](https://poesi.esi-bru.be/mod/resource/view.php?id=264) |
| Strategy | Identifier ce qui choisit un coup et ce qui vérifie sa validité ; distinguer joueur aléatoire valide et joueur avancé | Projet §3.4 |

## Préparer une petite modification

Ces exemples sont des propositions pédagogiques fondées sur le minimum « modification basique » de l’organisation, sans prétendre qu’ils seront demandés par JDK. Pour l’instant, préparer sur papier les classes et méthodes à toucher ; aucune modification n’est faite par l’agent.

- Déplacer un composant d’information dans une autre zone de l’interface.
- Ajouter une information déjà disponible dans le modèle à l’affichage.
- Adapter une condition de validation en expliquant les cas limites concernés.
- Ajouter une action simple en indiquant sa place dans MVC et, si nécessaire, dans Command.
- Expliquer ce qui se passerait si un second observateur était enregistré.

Pour chaque proposition : nommer les responsabilités, les données traversant les interfaces, le comportement attendu et les vérifications pertinentes. Le modèle doit rester indépendant des classes concrètes de vue et de contrôleur.

## Exploiter les commandes ASCII de JDK sans lancer l’application

Le [fichier JDK](https://poesi.esi-bru.be/pluginfile.php/9658/mod_folder/content/0/ascii_commands.txt?forcedownload=1) propose une séquence de création, coloration, déplacement, Undo/Redo, groupement et dégroupement, avec des erreurs et des appels annotés comme devant éviter un plantage.

Sur papier, suivre la liste des formes et les historiques après chaque commande. Expliquer : une commande invalide modifie-t-elle l’état ou l’historique ; que contient un groupe ; quelles informations permettent d’annuler une suppression ; que deviennent les possibilités de refaire après une nouvelle action ? Comparer les noms de commandes aux consignes de JDK : les exemples communs emploient parfois un autre vocabulaire. Aucun de ces textes n’a été exécuté.

## Vérifier sa compréhension des règles de Quoridor

Relire le **sujet du projet**, §2, et expliquer comment le modèle représente et garantit :

- les limites du plateau et les déplacements autorisés ;
- les sauts et diagonales dans les situations décrites ;
- une insertion de mur refusée, dont le cas où elle coupe le dernier chemin vers un but ;
- la réserve de murs, le changement de joueur et la détection de fin de partie ;
- la restauration de l’état après Undo/Redo.

Le projet conseille un parcours de graphe pour l’existence d’un chemin. Expliquer le raisonnement et ses données sans recopier une solution complète. Les niveaux de stratégie plus intelligents viennent après les objectifs de base selon le sujet ; le jeu jouable, l’architecture et l’explication du code restent prioritaires.

## Priorité immédiate : validation du continu

Selon [JDK, ASCII 3](https://poesi.esi-bru.be/mod/forum/discuss.php?d=99#p105) et [JDK, Météo 3](https://poesi.esi-bru.be/mod/forum/discuss.php?d=113#p119), faire valider les versions finales réduit la charge de défense ; sans validation, préparer des questions sur tous les commits. Reprendre les ISSUES/TODO, les patterns et la structure Git/Maven ; pouvoir expliquer son propre code et les scénarios. La remise ne garantit pas la validation. Objectifs personnels : Météo dès le 4 décembre si possible ; ASCII et Météo au plus tard le 10 décembre, pendant un cours uniquement. Une fois la validation effective confirmée, réorienter la préparation vers Quoridor.

## Préparation des travaux et documents

La grille demande toutes les réponses théoriques, les exercices et le projet. Préparer une carte courte des fonctionnalités vers les classes/méthodes pour s’entraîner à les retrouver ; ne pas supposer que cette carte sera autorisée pendant l’examen. Préparer aussi une explication d’un test important du modèle, de la structure Maven et de la documentation publique.

La remise commune est annoncée **le 4 janvier 2027 à 8 h 30** ; la défense collective C222/JDK est affichée **le 19 janvier, 9 h–18 h, salle 203**, sans créneau individuel établi. Confirmer les éventuelles consignes particulières. Les opérations Git, remises, lancements de tests et démonstrations mentionnées dans les supports n’ont pas été effectuées pendant cette collecte.
