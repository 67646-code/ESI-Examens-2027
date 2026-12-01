# 3WEB2A — Développement Web II

Analyse validée par l’utilisateur le 1er décembre 2026. SRE observé au laboratoire de C222 ; enseignant de théorie non observé dans la semaine consultée. Les ressources Moodle sont communes : les signatures MCD/JLC ne justifient pas de les écarter.

## Évaluation et conditions

- **4 ECTS**, prérequis officiel **2WEB1A**, 12 h de théorie et 36 h de laboratoire. L'[ECTS 2026–2027](https://ects.esi-bru.be/online/cours/ac2627_3web2a_3web2a.html) annonce une évaluation écrit-oral-machine à **100 %**, en première et seconde session.
- Les [modalités Moodle](https://poesi.esi-bru.be/mod/page/view.php?id=102), modifiées le 23 novembre 2026, décrivent une épreuve **sur machine à l'école** : compléter une application Spring fournie, respecter l'architecture et produire des fonctionnalités opérationnelles et du code de qualité. L’utilisateur confirme le 1er décembre : uniquement l’épreuve sur machine, sans oral distinct. Cette précision provient de l’utilisateur.
- [Calendrier](https://poesi.esi-bru.be/calendar/view.php?view=month&time=1798758000), événement 1594 : **mercredi 6 janvier 2027, 13 h 30–16 h 30**. Les deux blancs indiquent également trois heures. Horaire à revérifier avant l'épreuve.
- Internet bloqué ; stockage USB interdit ; fichiers préparés sur **Z: consultables en lecture seule**. Supports, références et extensions VSCode fournis sur le réseau de l'école. Le projet de départ est à copier sur C:, puis à remettre en archive à l'endroit désigné et à faire confirmer comme reçu. Ce sont les consignes observées, aucune de ces actions n'a été exécutée ici.
- Les projets de départ des blancs fixent **Java 17 et Spring Boot 3.5.1** dans leur `pom.xml`. Les sujets interdisent de changer ces versions, les propriétés fournies ou la structure imposée par `data.sql`. Ne pas remplacer ces projets par un projet généré avec les versions du moment.

L'[annonce de l'équipe du 23 novembre](https://poesi.esi-bru.be/mod/forum/discuss.php?d=116#p122), retrouvée via Gmail, confirme ces modalités et précise que **Git est bloqué** également. Préparer les fichiers personnels sur Z: en lecture seule ; ressources et extensions via eCours, remise via eCasier. [Guide VSCode hors ligne](https://poesi.esi-bru.be/mod/page/view.php?id=2101) et [ressources d'examen](https://poesi.esi-bru.be/course/section.php?id=175). Les deux blancs seront abordés durant les laboratoires restants.

## Corpus et barèmes disponibles

Deux **examens blancs**, datés du **20 novembre 2026** : [STIB](https://poesi.esi-bru.be/mod/resource/view.php?id=2086) et [Assignment](https://poesi.esi-bru.be/mod/resource/view.php?id=2085), accompagnés de projets de départ. Aucun ancien examen réel ni corrigé d'examen identifié dans le périmètre inspecté. Le forum n'a pas été parcouru directement lors de la collecte initiale ; annonce du 23 novembre retrouvée ensuite via Gmail.

Le tableau suivant compte les blocs présents dans ces deux blancs. Ce petit corpus fourni pour l'entraînement ne permet pas de prédire le sujet de janvier. Les points sont ceux de chaque bloc complet ; aucune sous-pondération n'est inventée.

| Bloc | Fréquence dans les blancs | STIB, sur 20 | Assignment, sur 20 | Références |
|---|---|---|---|---|
| Persistance : entités, associations, identifiant généré, données SQL | 2/2 | 4 (20 %) | 3 (15 %) | STIB Q1 p.2 ; Assignment Q1 p.2 |
| Page de liste Thymeleaf | 2/2 | 4 (20 %) | 4 (20 %) | STIB Q3 p.2–3 ; Assignment Q2 p.2–3 |
| Page de détail et collection vide | 2/2 | 4 (20 %) | 4 (20 %) | STIB Q4 p.3 ; Assignment Q3 p.3–4 |
| Formulaire et traitement POST | 2/2 | 4 (20 %) | 5 (25 %) | STIB Q6 p.3–4 ; Assignment Q5 p.4–5 |
| Requête dérivée | 2/2 | 1 (5 %) | 1 (5 %) | STIB Q2 p.2 ; Assignment Q7 p.5 |
| Page d'erreur HTTP | 2/2 | 1 (5 %) | 1 (5 %) | STIB Q5 p.3 : 400 ; Assignment Q4 p.4 : 404 |
| Service JSON | 2/2 | 2 (10 %) | 2 (10 %) | STIB Q7 p.4 ; Assignment Q6 p.5 |
| **Total des blocs distincts** | | **20** | **20** | Pas de double comptage |

Les listes et détails représentent donc ensemble **8/20 dans chacun des blancs**. Cela ne mesure pas un poids isolé de Thymeleaf : contrôleurs, accès aux données, navigation et réutilisation y participent aussi.

Différences utiles pour varier l'entraînement :

- STIB : adresse liée à une station, identifiant de détail transmis en paramètre de requête, API de détail avec associations et risque de cycles JSON.
- Assignment : attribution entre enseignant et tâche, détail avec identifiant dans le chemin, recherche d'un doublon enseignant/tâche et mise à jour de la quantité.
- Messages de validation du formulaire : explicitement demandés dans **Assignment seulement, 1/2**. STIB exige les annotations de contrainte dans la persistance, mais exclut expressément la vérification d'intégrité et l'ordre des dates pour son formulaire. Ne pas généraliser cette exclusion à janvier.
- Éviter les cycles JSON : explicitement demandé dans **STIB seulement, 1/2**. Les collections vides et la réutilisation de vues sont demandées dans **2/2**.

Détails traçables : [analyse-examens.csv](analyse-examens.csv), 14 blocs notés, et [frequences-notions.csv](frequences-notions.csv). Toutes les fréquences d'**anciens examens réels** restent non calculables.

## Priorités de préparation

| Niveau | Compétences | Justification |
|---|---|---|
| P0 | Lire le projet fourni ; Java, classes, collections, annotations ; comprendre le trajet requête → contrôleur → service/façade → repository → vue | Prérequis transversaux ; architecture et fonctionnement exigés dans les modalités, syllabus chap. 10–11 et TD04 |
| P0 | Mapper les entités, clés et associations en respectant les clés étrangères imposées ; initialiser les données | Bloc persistance 2/2 ; TD05–07 ; préalable aux pages demandées |
| P0 | Construire listes et détails avec Thymeleaf, navigation, layout/fragments, affichage conditionnel et cas vide | 8/20 ensemble dans chaque blanc ; TD02, TD06 et TD07 |
| P0 | Traiter un formulaire POST, lier les champs au modèle, enregistrer puis rediriger ; restituer les erreurs lorsque demandé | Bloc formulaire 2/2 ; TD03 et TD08 ; 4 ou 5 points par bloc |
| P0 | Écrire une requête dérivée liée aux relations ; construire une réponse JSON et éviter les cycles si nécessaire | Blocs autonomes 2/2 ; TD09–10. Les cycles n'apparaissent explicitement que dans STIB |
| P1 | Pages 400/404, contraintes Jakarta et messages de validation ; statuts et paramètres HTTP | Présents dans les sujets ; TD02, TD08 et TD10. Les sous-notions n'ont pas de barème individuel |
| P1 | Injection, beans/portées, conventions des couches, Lombok, génération des identifiants et relations bidirectionnelles | Cours et TD04/07/08 ; qualité d'architecture évaluée, pas de points isolés publiés |
| P1 | `@Query`/JPQL et limites des requêtes dérivées | TD09 et chapitre 12 des slides ; aucun blanc ne les impose : 0/2 pour JPQL imposé, sans exclusion du programme |
| P1, périmètre à confirmer | Authentification, internationalisation/localisation et migrations | Mentionnés dans l'ECTS ; authentification non demandée dans les deux blancs et pas de chapitre dédié dans les TD01–10 consultés. Confirmer matière réellement vue et exclusions |
| P1, préparation matérielle | Savoir retrouver les références hors ligne et suivre l'installation des extensions VSIX autorisées | Conditions Moodle ; guide d'extensions modifié le 30 novembre. Aucune installation effectuée |
| P2 | Variantes supplémentaires après réussite des deux canevas : autres modèles, requêtes plus complexes et cas limites du programme | Approfondissement proposé ; faible fréquence dans un corpus de deux blancs ne prouve pas une faible importance réelle |
| P3 | Refaire le CSS fourni, mémoriser les livres entiers ou moderniser l'outillage des projets d'examen | Feuilles de style et bases de projet fournies ; versions imposées. Bibliographie complémentaire repérée, non téléchargée |

Les sept blocs communs sont tous à travailler. Le classement propose un ordre d'apprentissage et ne garantit ni points rapides ni indépendance des questions. La persistance et l'architecture conditionnent plusieurs fonctionnalités suivantes.

## Cohérence des sources et limites

Le syllabus porte « 2025 » en couverture mais indique une version du **28 août 2026**. Le TD04 conserve l'année **2025–2026** et une version du **6 octobre 2025**, tout en étant publié dans le cours actuel. Ces indices de réemploi ne prouvent pas à eux seuls un changement de programme. Aucun corpus antérieur comparable n'a été obtenu.

La notice Lombok du 19 octobre décrit une adaptation de configuration pour les laboratoires. Les blancs interdisant de changer les versions/propriétés fournies, ne pas appliquer un changement de configuration d'examen sans consigne de l'enseignant. Aucun `pom.xml` n'a été modifié.

STIB présente l'application comme permettant consultation/suppression, tandis que les étapes notées demandent notamment l'ajout. La suppression n'est pas comptée comme un bloc noté. Certaines formulations du formulaire parlent d'ajout de station alors que la fonctionnalité demandée est l'ajout de perturbation : incohérence à garder en tête, sans ajouter d'exigence inventée.

32 fichiers téléchargés, environ **86,2 Mo** : syllabus, 13 chapitres de slides, 10 TD, logo, deux projets de TD, deux sujets blancs, leurs deux bases de projet et l'archive de références d'examen. Les contenus des ZIP ont été inventoriés sans lancer Maven, les tests, les applications ou les scripts. Les deux bases sont des squelettes, pas des corrigés.

Les droits et notices restent attachés aux sources ; aucune redistribution GitHub à ce stade. Le [catalogue](../../ressources.csv) distingue ressources lues, inventoriées et complémentaires. La sélection d'entraînement figure dans [entrainement.md](entrainement.md).

Validation utilisateur reçue le 1er décembre : uniquement l’épreuve sur machine. L’utilisateur ne connaît pas la matière restante ni le statut de l’authentification ; ces points restent inconnus et ne constituent pas des exclusions. La collecte peut passer à Windows.
