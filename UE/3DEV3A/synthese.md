# 3DEV3A — Développement III

**Analyse validée par l’utilisateur le 1er décembre 2026 : matière terminée, toutes les consignes en ligne, consignes particulières JDK complétées ensuite via Gmail.** JDK est l’enseignant observé auparavant pour C222 ; le calendrier de défense actuel indique également JDK pour ce groupe. Sources communes et dossier JDK inspectés, sans consulter de notes d’étudiants.

## Modalités actuelles

L’[ECTS 2026–2027](https://ects.esi-bru.be/online/cours/ac2627_3dev3a_3dev3a.html) annonce 4 ECTS, 48 h de laboratoire, sans prérequis ni corequis officiel. En première session : **30 % de contrôle continu, 70 % en session**, présentation et défense des exercices et du projet. En seconde session : écrit-oral-machine **100 %**.

Le document [Organisation et consignes](https://poesi.esi-bru.be/mod/resource/view.php?id=257), version du **13 septembre 2026**, précise pour janvier : **oral-machine**, présentation, défense et **modifications** des travaux. La participation est conditionnée à la remise de l’entièreté du projet fonctionnel ; réussir suppose de défendre le projet et les travaux continus non dispensés par JDK ; voir les validations anticipées ci-dessous. Les consignes particulières de l’enseignant peuvent compléter les règles communes.

Le minimum demandé pendant la défense est de pouvoir :

- expliquer l’utilité et le fonctionnement d’une ligne, d’une boucle ou d’une méthode **sans lire les commentaires** ;
- retrouver directement les portions de code responsables d’une fonctionnalité ;
- écrire une modification basique **sans aide de l’IA**, par exemple déplacer un composant graphique ou modifier une fonctionnalité simple.

Le document précise que ces minima ne garantissent pas la réussite, mais que leur absence entraîne un échec sévère. Le droit aux notes, à Internet ou à une aide-mémoire n’est pas établi par les documents inspectés : ne pas reprendre les conditions d’une autre UE.

## Consignes particulières de JDK (complément Gmail, 1er décembre)

Les annonces [ASCII 3 du 14 novembre](https://poesi.esi-bru.be/mod/forum/discuss.php?d=99#p105) et [Météo 3 du 21 novembre](https://poesi.esi-bru.be/mod/forum/discuss.php?d=113#p119) précisent que la validation du continu permet de se concentrer sur Quoridor ; JDK indique explicitement qu'ASCII validé ne sera plus repris à l'examen. Pour Météo, la validation permet également de laisser le travail derrière soi. Sans validation finale, il annonce une forte probabilité d'interrogation sur toute ligne de tout commit, y compris le code généré par IA. Le plafond de note peut évoluer selon l'historique Git. La remise seule ne vaut pas validation.

Priorité P0 immédiate : relire les retours ISSUES/TODO, corriger ASCII/Météo, comprendre les patterns et demander une relecture/validation en cours. L'utilisateur précise le 1er décembre que la remise se fait uniquement pendant un cours. Objectifs personnels : Météo le **4 décembre si possible**, ASCII et Météo remis **au plus tard le 10 décembre** avec demande de validation. Ces cibles ne sont pas des échéances officielles et aucune validation personnelle n'est acquise.

## Dates utiles

| Échéance | Constat | Limite |
|---|---|---|
| Météo : remise anticipée | **Vendredi 4 décembre 2026** | Cible personnelle si le cours le permet |
| ASCII et Météo : remise et demande de validation | **Jeudi 10 décembre 2026 au plus tard** | Cible personnelle ; remise en cours uniquement, validation à obtenir |
| Remise du projet et des travaux | **Lundi 4 janvier 2027, 8 h 30** | Date butoir du sujet Quoridor, PDF p. 2 ; utilisateur : toutes les consignes sont en ligne, aucune supplémentaire signalée |
| Défenses C222 | **Mardi 19 janvier 2027, 9 h–18 h, salle 203, JDK** | Événement 1589 du calendrier ; plage collective, pas une durée individuelle de neuf heures |

Sources : [projet Quoridor](https://poesi.esi-bru.be/mod/resource/view.php?id=1987), version du **12 novembre 2026**, et [calendrier janvier](https://poesi.esi-bru.be/calendar/view.php?view=month&time=1798758000). Aucun créneau individuel n’a été trouvé dans le périmètre inspecté. Les remises ASCII/Météo affichées sur Moodle sont des échéances du contrôle continu d’octobre/novembre, distinctes de la défense de janvier.

## Pondérations et grille indicative

La [grille d’évaluation](https://poesi.esi-bru.be/mod/resource/view.php?id=258), déposée le **24 septembre 2026** selon Moodle, se présente explicitement comme **indicative et adaptable par chaque enseignant**. Sa date de dépôt n’est pas une date de version imprimée.

| Partie | Part de la note finale en première session |
|---|---|
| ASCII | 12 % |
| Météo | 10 % |
| Réponses théoriques | 8 % |
| **Total continu** | **30 %** |
| Examen/défense | **70 %** |
| **Total UE** | **100 %** |

Les 12 + 10 + 8 composent les 30 %, ils ne s’y ajoutent pas. La grille annonce une pondération du continu selon la présence, relevée pendant les sept premières semaines ; aucune note ni présence individuelle n’a été consultée et aucune note finale n’est calculée ici.

Pour les 70 % de session, la grille décrit une **appréciation globale de la maîtrise**, sans attribuer de points à chaque concept. Il serait donc faux d’inventer une part de points pour Observer, les tests ou les règles du jeu.

Les critères minimaux de la grille sont : **jeu complet et jouable de bout en bout dans JavaFX, architecture MVC, façade et Command globalement respectés**. Un petit bug ne suffit pas nécessairement à invalider la jouabilité. Les autres critères comprennent :

- Command/Undo/Redo : invoker, interface des commandes, historique dans les commandes/invoker, logique métier dans les classes appropriées ;
- découpage JavaFX en classes par zones de l’écran ;
- modèle sans dépendance vers une vue ou un contrôleur concret ; notifications Observer depuis le modèle ;
- tests de la façade ou des éléments essentiels du modèle ;
- encapsulation par la façade, qualité, anglais, documentation et suivi Git ;
- joueur automatique, d’abord aléatoire, puis niveaux plus intelligents.

La grille et ses tableaux PDF p. 1, 3 et 4 ont été examinés visuellement. Le [relevé des critères](criteres-evaluation.csv) distingue pondérations globales, total parent et critères sans sous-barème.

## Corpus et méthode de préparation

**Aucun ancien sujet ou corrigé d’examen identifié** dans la page du cours et le dossier JDK inspectés. `analyse-examens.csv` contient seulement l’en-tête ; les fréquences sont **non calculables**, jamais 0 %. La grille actuelle et le projet ne sont pas des anciens examens, et les occurrences de patterns dans les supports ne sont pas des statistiques historiques.

L’entraînement repose donc sur **les compétences explicitement demandées pendant la défense**, les travaux ASCII/Météo et le projet actuel, pas sur une banque de questions supposées déjà posées par JDK. Les exemples de questions du document d’entraînement sont des propositions pédagogiques.

## Priorités proposées

P0–P3 est un ordre de travail, pas une probabilité ni un sous-barème. L’utilisateur confirme la matière terminée et toutes les consignes en ligne ; les consignes JDK retrouvées dans Gmail précisent les validations anticipées.

| Niveau | Compétence à préparer | Fondement |
|---|---|---|
| P0 | Expliquer et localiser son propre code ; justifier les choix et préparer une petite modification sans IA | Minima explicites de la défense, organisation p. 2–3 ; aucune connaissance du code personnel n’est présumée ici |
| P0 | Modèle complet, règles de Quoridor, état cohérent et façade qui empêche les actions invalides | Projet §2–3.1 ; critères minimaux jouabilité/façade |
| P0 | MVC, notifications Observer et chemin d’un événement utilisateur jusqu’à la mise à jour des vues | Grille p. 3–4 ; Météo 2–3 ; projet §3.5 |
| P0 | Command, historique, annulation et réexécution ; séparation avec le métier | Critère minimum Command ; ASCII 3 ; projet §3.3 |
| P0 | JavaFX : structure de la scène, composants, événements et modification simple de l’interface | Grille p. 3 ; chap. JavaFX et projet §3.5 |
| P0 | Comprendre les tests du modèle : contrat vérifié, préparation, résultat attendu et limites | Exigence de grille/projet ; ce classement n’autorise pas leur exécution par l’agent |
| P1 | Composite et groupes de formes, regex et groupes capturants | Travaux ASCII 2–3 ; à défendre si non validés par JDK |
| P1 | OO/UML, interfaces, polymorphisme, génériques, lambdas et exceptions employés dans les travaux | Organisation, ECTS, onze séances théoriques ; toutes les réponses théoriques sont demandées dans le dépôt |
| P1 | Strategy et joueur aléatoire valide ; expliquer l’objectif et la responsabilité de la stratégie | Projet §3.4 ; logique automatique de base requise |
| P1 | Anglais du code/documentation/commits, Maven standard, Javadoc publique et structure du dépôt | Organisation p. 1–2, grille p. 1–2 ; pas de version Java/Maven ajoutée à partir d’une supposition |
| P2 | Stratégies de jeu plus avancées et exemples complémentaires | Le projet les propose **après** les objectifs de base ; ne pas sacrifier le jeu jouable et l’architecture pour ces ajouts |
| P3 | Visionnage exhaustif des vidéos supplémentaires et étude de tous les dépôts d’exemples | Compléments repérés, sans preuve qu’une exploration complète soit nécessaire à la défense |

## Quoridor : périmètre à pouvoir défendre

Le projet demande un modèle testé/documenté, une vue console puis une vue JavaFX, avec façade, MVC, Observer et Command. Le joueur humain affronte des joueurs machines ; le texte évoque trois machines sur quatre joueurs tout en définissant les règles pour deux et quatre joueurs : garder les modalités spécifiques de JDK si elles précisent le périmètre.

Pour préparer les explications, relire les règles du sujet : plateau impair de **5 à 19**, déplacements et sauts, limites des murs, réserve de murs selon la taille/nombre de joueurs, conservation d’un chemin vers le but pour chaque joueur, victoire et cas de partie nulle ajoutés par l’énoncé. Le sujet conseille les parcours de graphes d’ALG3 pour vérifier les chemins. Le texte du projet comprend des adaptations au jeu commercial : ne pas remplacer ses règles par des règles trouvées ailleurs.

Le modèle doit garder la maîtrise de sa cohérence, y compris si une méthode de façade est appelée au mauvais moment. La préparation consiste à être capable d’expliquer cette garantie et son lien avec les tests, pas à affirmer que le projet personnel la respecte : aucun code personnel n’a été inspecté dans cette collecte.

## Supports, différences et réserves

Les onze séances théoriques, les trois ASCII, les trois Météo, le rappel MVC de DEV2 et les aides UML sont conservés. Le document Observer imprime **2025–2026** mais porte une version du **20 octobre 2026** et est publié dans le cours actuel ; aucune exclusion ne s’en déduit. Les deux aides UML sont datées des **3 et 4 novembre 2025** : deux variantes proches, pas deux notions supplémentaires.

Le support Observer p. 3 recommande d’abord de ne pas donner accès aux mutateurs, puis écrit qu’une façade ne doit donner accès qu’aux méthodes « mutatrices », alors que son diagramme p. 4 n’expose que `getState`. Cette phrase est contradictoire : pour cet exemple, lire **accès en lecture**. Certains extraits sont illustratifs et comportent aussi des coquilles ; aucun audit complet ni compilation n’a été effectué.

Le texte organisation impose un nom de fichier théorique avec matricule, tandis que l’arborescence du projet affiche `theory.md` ; des exemples de packages ASCII omettent aussi `dev3` par rapport à la règle générale. Conserver les consignes spécifiques de JDK pour trancher ces différences, sans renommer le travail personnel pendant cette collecte.

Le [fichier de commandes ASCII de JDK](https://poesi.esi-bru.be/pluginfile.php/9658/mod_folder/content/0/ascii_commands.txt?forcedownload=1) contient des exemples valides/invalides, Undo/Redo et group/ungroup : **données lues seulement**, aucune commande exécutée. Les différences de vocabulaire avec certains exemples communs (`circle`/`disc`, `remove`/`delete`) sont à reconnaître, pas à imposer arbitrairement au programme personnel.

## Collecte et validation

**24 fichiers : 23 PDF et 1 TXT, 15 266 942 octets.** Sources, extractions et inventaire SHA-256 sont dans `collecte-locale/3DEV3A/`, exclu de Git. Le document de notes temporaires du dossier JDK est seulement repéré : **ni ouvert ni téléchargé**. Chat/forum, vidéos et dépôts de code complémentaires non explorés ; aucun résultat individuel récupéré.

Aucun projet personnel ou dépôt de remise modifié ; aucune compilation, application, commande ASCII, test ou benchmark exécuté. Les consignes Maven, Git, remises et tests des documents restent des exigences pédagogiques, sans exécution par l’agent. Aucune publication.

L’utilisateur confirme le **1er décembre 2026** que la matière est terminée, que tout est en ligne et valide l’analyse. Les consignes complémentaires JDK sont désormais documentées ci-dessus ; aucune autre exclusion générale n’est établie. Les limites documentaires sur la documentation autorisée et le créneau individuel subsistent sans bloquer la suite ; ne pas redemander les confirmations acquises. Passage à **3OMA1RI — Outils mathématiques appliqués** dans le rythme convenu.
