# WEB2 — Ordre d'entraînement proposé

Analyse documentaire uniquement : aucune application, compilation, suite de tests ou simulation chronométrée lancée. Les étapes ci-dessous décrivent un travail à faire ultérieurement, sans fournir de solution complète.

## Ressources principales

- [STIB : énoncé](https://poesi.esi-bru.be/mod/resource/view.php?id=2086) et [projet de départ](https://poesi.esi-bru.be/mod/resource/view.php?id=2088).
- [Assignment : énoncé](https://poesi.esi-bru.be/mod/resource/view.php?id=2085) et [projet de départ](https://poesi.esi-bru.be/mod/resource/view.php?id=2089).
- [Références disponibles à l'examen](https://poesi.esi-bru.be/mod/resource/view.php?id=2090) : archive de PDF et aide-mémoire sur layouts, requêtes, JPA, validation, JSON et extensions. C'est de la documentation, pas un corrigé.
- [Modalités](https://poesi.esi-bru.be/mod/page/view.php?id=102) et [installation hors ligne des extensions](https://poesi.esi-bru.be/mod/page/view.php?id=2101). Ne pas installer ni exécuter quoi que ce soit dans cette phase de collecte.

## Progression

| Étape | Travail à préparer | Support ciblé |
|---|---|---|
| 1 | Identifier les couches, routes, entités, clés et fichiers fournis ; lire le schéma et `data.sql` avant de compléter les classes | Blancs p.1–2 ; syllabus chap. 8–11 ; TD05–07 |
| 2 | Expliquer puis mapper les relations et identifiants en restant compatible avec le script SQL | STIB Q1 et Assignment Q1 ; TD05–07 |
| 3 | Construire un tableau et une page de détail partageant layout/fragments ; prévoir une collection vide | STIB Q3–4 ; Assignment Q2–3 ; TD02 et TD06 |
| 4 | Distinguer `/station?number=...` et `/instructors/{id}` ; suivre la donnée depuis l'URL jusqu'à la vue | Blancs détail ; TD01–03 ; slides Spring MVC |
| 5 | Préparer le canevas formulaire → POST → enregistrement → redirection ; ajouter les erreurs de validation lorsqu'elles sont demandées | STIB Q6 puis Assignment Q5 ; TD03 et TD08 |
| 6 | Écrire les signatures de requêtes dérivées demandées et expliquer le traitement des doublons d'Assignment | STIB Q2 ; Assignment Q7 ; TD09 |
| 7 | Préparer une API de liste puis de détail ; préciser le JSON et les risques de cycles des relations | Assignment Q6 puis STIB Q7 ; TD10 |
| 8 | Situer les pages d'erreur 400/404 et les erreurs de conversion ; ne pas confondre page HTML d'erreur et statut d'une API | STIB Q5 ; Assignment Q4 ; TD02/08/10 |

Commencer avec STIB comme premier canevas, puis utiliser Assignment pour vérifier le transfert vers un autre modèle et la validation de formulaire. Cet ordre est pédagogique : il ne signifie pas que STIB est plus probable à l'examen.

## Préparation des références hors ligne

Les modalités autorisent les fichiers préparés sur Z: en lecture seule. Proposition à valider avec les consignes de l'école : y préparer un index court renvoyant aux ressources autorisées, avec les rubriques entités/associations, contrôleurs, formulaires, Thymeleaf, requêtes dérivées et JSON. Aucun dépôt sur Z: ni connexion au réseau de l'école n'a été effectué ici.

Les deux projets de départ utilisent Java 17 et Spring Boot 3.5.1 ; leurs versions ne doivent pas être remplacées pendant la préparation de ces sujets. Ne pas transformer le travail en création d'une application complète depuis zéro : l'examen évalue la modification d'une base fournie.

Une répétition sur machine ou chronométrée nécessitera l'autorisation de l'utilisateur avant toute exécution par l'agent. Le professeur recommande les machines de l'école pour reproduire l'environnement réel ; l'archive Moodle permet aussi une préparation à domicile. Aucun résultat de fonctionnement n'est revendiqué à partir de la seule lecture des fichiers.
